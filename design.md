# Design Document: AI Code Mentor

## Overview

AI Code Mentor is a pedagogical reasoning safety layer that audits AI-generated code explanations before presenting them to students. The system validates explanations by executing student code, collecting execution traces, verifying algorithmic invariants, and checking if AI-generated claims align with actual code behavior.

The MVP focuses exclusively on Binary Search algorithm verification using Python 3. The architecture follows a pipeline pattern: Client Request → FastAPI Backend → Trace Collection → Invariant Verification → Claim Extraction → Alignment Checking → Response.

### Key Design Principles

1. **Security First**: Student code executes in isolated subprocesses with strict timeouts and resource limits
2. **Stateless Operation**: Each request is independent, enabling horizontal scaling
3. **Fail-Safe**: Any verification failure results in audit_status=false
4. **Transparency**: All violations and misalignments are reported to educators

## Architecture

### System Architecture Pipeline

```
┌─────────────┐
│   Client    │
│  (React UI) │
└──────┬──────┘
       │ POST /api/v1/audit
       │ {student_code, ai_explanation}
       ▼
┌─────────────────────────────────────────┐
│         FastAPI Backend                 │
│  ┌───────────────────────────────────┐  │
│  │  Request Validator                │  │
│  └────────────┬──────────────────────┘  │
│               ▼                          │
│  ┌───────────────────────────────────┐  │
│  │  Trace Collector                  │  │
│  │  - AST parsing                    │  │
│  │  - Code instrumentation           │  │
│  │  - Secure subprocess execution    │  │
│  └────────────┬──────────────────────┘  │
│               ▼                          │
│  ┌───────────────────────────────────┐  │
│  │  Invariant Engine                 │  │
│  │  - Binary Search invariants       │  │
│  │  - Trace verification             │  │
│  └────────────┬──────────────────────┘  │
│               ▼                          │
│  ┌───────────────────────────────────┐  │
│  │  Claim Parser                     │  │
│  │  - Amazon Bedrock (Claude 3)      │  │
│  │  - Structured claim extraction    │  │
│  └────────────┬──────────────────────┘  │
│               ▼                          │
│  ┌───────────────────────────────────┐  │
│  │  Alignment Checker                │  │
│  │  - Claim vs trace verification    │  │
│  └────────────┬──────────────────────┘  │
│               ▼                          │
│  ┌───────────────────────────────────┐  │
│  │  Response Builder                 │  │
│  └────────────┬──────────────────────┘  │
└───────────────┼──────────────────────────┘
                ▼
       ┌─────────────────┐
       │  JSON Response  │
       │  {audit_status, │
       │   violations,   │
       │   safe_text}    │
       └─────────────────┘
```

### AWS Cloud Architecture

```
┌──────────────────────────────────────────────────┐
│                  AWS Cloud                       │
│                                                  │
│  ┌────────────────┐         ┌────────────────┐  │
│  │  AWS Amplify   │         │  Amazon        │  │
│  │  (React UI)    │         │  Bedrock       │  │
│  │                │         │  (Claude 3)    │  │
│  └────────────────┘         └────────────────┘  │
│         │                            ▲           │
│         │                            │           │
│         ▼                            │           │
│  ┌────────────────┐                 │           │
│  │  API Gateway   │                 │           │
│  │  (REST API)    │                 │           │
│  └────────┬───────┘                 │           │
│           │                          │           │
│           ▼                          │           │
│  ┌────────────────┐                 │           │
│  │  EC2 t3.micro  │─────────────────┘           │
│  │  or Lambda     │                              │
│  │  (FastAPI)     │                              │
│  └────────────────┘                              │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Deployment Options:**
- **Option A (EC2)**: Single t3.micro instance running FastAPI with uvicorn
- **Option B (Lambda)**: Serverless deployment with API Gateway integration

## Components and Interfaces

### 1. Request Validator

**Responsibility**: Validate incoming API requests

**Interface**:
```python
def validate_request(payload: dict) -> ValidationResult:
    """
    Validates the audit request payload.
    
    Args:
        payload: Dictionary containing 'student_code' and 'ai_explanation'
    
    Returns:
        ValidationResult with is_valid flag and error messages
    """
```

**Validation Rules**:
- Both `student_code` and `ai_explanation` must be present and non-empty strings
- `student_code` must be valid Python 3 syntax (checked via ast.parse)
- Maximum code length: 5000 characters
- Maximum explanation length: 10000 characters

### 2. Trace Collector

**Responsibility**: Instrument and execute student code to collect execution traces

**Interface**:
```python
def collect_trace(student_code: str, test_inputs: List[TestCase]) -> ExecutionTrace:
    """
    Instruments code and collects execution trace.
    
    Args:
        student_code: Python code implementing Binary Search
        test_inputs: List of test cases (array, target) to execute
    
    Returns:
        ExecutionTrace containing variable states and control flow
    """
```

**Implementation Strategy**:
1. Parse code using `ast.parse()` to validate syntax
2. Inject tracing hooks using AST transformation:
   - Capture variable assignments
   - Track loop iterations
   - Record function calls and returns
3. Execute instrumented code in subprocess with:
   - Timeout: 5 seconds
   - Memory limit: 256MB
   - No network access
   - No file system access
4. Collect trace data via stdout/stderr capture

**Test Cases for Binary Search**:
```python
test_cases = [
    ([1, 2, 3, 4, 5], 3),      # Target in middle
    ([1, 2, 3, 4, 5], 1),      # Target at start
    ([1, 2, 3, 4, 5], 5),      # Target at end
    ([1, 2, 3, 4, 5], 6),      # Target not found
    ([1], 1),                   # Single element found
    ([1], 2),                   # Single element not found
    ([], 1),                    # Empty array
]
```

### 3. Invariant Engine

**Responsibility**: Verify Binary Search invariants against execution traces

**Interface**:
```python
def verify_invariants(trace: ExecutionTrace) -> InvariantResult:
    """
    Verifies Binary Search invariants.
    
    Args:
        trace: Execution trace from code execution
    
    Returns:
        InvariantResult with violated_invariants list
    """
```

**Binary Search Invariants**:

1. **Search Space Validity**: `low <= high` during active search
2. **Midpoint Calculation**: `mid = (low + high) // 2` or `mid = low + (high - low) // 2`
3. **Monotonic Reduction**: Search space size decreases each iteration
4. **Bounds Integrity**: `0 <= low <= len(array)` and `0 <= high <= len(array)`
5. **Array Access Safety**: All array accesses use valid indices

**Invariant Checking Logic**:
```python
for step in trace.steps:
    if 'low' in step.vars and 'high' in step.vars:
        # Check search space validity
        if step.vars['low'] > step.vars['high']:
            violations.append(InvariantViolation(
                invariant="search_space_validity",
                step=step.number,
                message=f"low ({step.vars['low']}) > high ({step.vars['high']})"
            ))
```

### 4. Claim Parser

**Responsibility**: Extract testable claims from AI explanations using Amazon Bedrock

**Interface**:
```python
def extract_claims(ai_explanation: str) -> List[Claim]:
    """
    Extracts structured claims from AI explanation.
    
    Args:
        ai_explanation: Text explanation from AI system
    
    Returns:
        List of Claim objects with type and content
    """
```

**Bedrock Integration**:
```python
import boto3

bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

prompt = f"""Extract specific algorithmic claims from this explanation about Binary Search code:

{ai_explanation}

Return a JSON list of claims in this format:
[
  {{"type": "invariant", "claim": "the search space boundaries satisfy low <= high"}},
  {{"type": "behavior", "claim": "the midpoint is calculated as (low + high) // 2"}},
  {{"type": "behavior", "claim": "the search space reduces by half each iteration"}}
]

Focus on claims about:
- Variable relationships and invariants
- Control flow and loop behavior
- Boundary conditions
- Algorithmic correctness
"""

response = bedrock.invoke_model(
    modelId='anthropic.claude-3-sonnet-20240229-v1:0',
    body=json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1000,
        "messages": [{
            "role": "user",
            "content": prompt
        }]
    })
)
```

**Claim Types**:
- `invariant`: Properties that must hold throughout execution
- `behavior`: Specific actions or computations the code performs
- `termination`: Claims about when/how the algorithm terminates

### 5. Alignment Checker

**Responsibility**: Verify extracted claims against execution traces

**Interface**:
```python
def check_alignment(claims: List[Claim], trace: ExecutionTrace, 
                   invariant_result: InvariantResult) -> AlignmentResult:
    """
    Verifies claims against execution evidence.
    
    Args:
        claims: Extracted claims from AI explanation
        trace: Execution trace from code
        invariant_result: Results from invariant verification
    
    Returns:
        AlignmentResult with misaligned_claims list
    """
```

**Alignment Logic**:

For each claim:
1. **Invariant Claims**: Check if the claimed invariant appears in `invariant_result.violated_invariants`
   - If violated → claim is misaligned
   - If not violated → claim is aligned

2. **Behavior Claims**: Parse claim to extract expected behavior, then search trace for evidence
   - Example: "midpoint is calculated as (low + high) // 2"
   - Search trace for `mid` assignments
   - Verify the calculation matches the claim

3. **Termination Claims**: Verify loop exit conditions in trace match claimed behavior

### 6. Response Builder

**Responsibility**: Construct final audit response

**Interface**:
```python
def build_response(invariant_result: InvariantResult, 
                  alignment_result: AlignmentResult,
                  ai_explanation: str) -> AuditResponse:
    """
    Builds the final audit response.
    
    Args:
        invariant_result: Invariant verification results
        alignment_result: Claim alignment results
        ai_explanation: Original AI explanation
    
    Returns:
        AuditResponse with audit_status and details
    """
```

**Response Logic**:
```python
audit_status = (
    len(invariant_result.violated_invariants) == 0 and
    len(alignment_result.misaligned_claims) == 0
)

return AuditResponse(
    audit_status=audit_status,
    violated_invariants=invariant_result.violated_invariants,
    misaligned_claims=alignment_result.misaligned_claims,
    safe_explanation=ai_explanation if audit_status else None
)
```

## Data Models

### ExecutionTrace

```python
@dataclass
class ExecutionStep:
    step_number: int
    line_number: int
    vars: Dict[str, Any]  # Variable name -> value
    operation: str        # Description of operation

@dataclass
class ExecutionTrace:
    test_case: TestCase
    steps: List[ExecutionStep]
    return_value: Any
    exception: Optional[Exception]
```

### InvariantViolation

```python
@dataclass
class InvariantViolation:
    invariant_name: str
    step_number: int
    message: str
    vars_snapshot: Dict[str, Any]
```

### Claim

```python
@dataclass
class Claim:
    claim_type: str  # 'invariant', 'behavior', 'termination'
    claim_text: str
    confidence: float  # 0.0 to 1.0
```

### AuditResponse

```python
@dataclass
class AuditResponse:
    audit_status: bool
    violated_invariants: List[InvariantViolation]
    misaligned_claims: List[Claim]
    safe_explanation: Optional[str]
    execution_time_ms: int
```

## API Contract

### POST /api/v1/audit

**Request**:
```json
{
  "student_code": "def binary_search(arr, target):\n    low = 0\n    high = len(arr) - 1\n    while low <= high:\n        mid = (low + high) // 2\n        if arr[mid] == target:\n            return mid\n        elif arr[mid] < target:\n            low = mid + 1\n        else:\n            high = mid - 1\n    return -1",
  "ai_explanation": "This code implements binary search. It maintains two pointers, low and high, that define the search space. In each iteration, it calculates the midpoint and compares the element at that position with the target. The search space is halved each iteration by adjusting either low or high. The algorithm maintains the invariant that low <= high during active search."
}
```

**Response (Success)**:
```json
{
  "audit_status": true,
  "violated_invariants": [],
  "misaligned_claims": [],
  "safe_explanation": "This code implements binary search. It maintains two pointers, low and high, that define the search space. In each iteration, it calculates the midpoint and compares the element at that position with the target. The search space is halved each iteration by adjusting either low or high. The algorithm maintains the invariant that low <= high during active search.",
  "execution_time_ms": 234
}
```

**Response (Failure - Invariant Violation)**:
```json
{
  "audit_status": false,
  "violated_invariants": [
    {
      "invariant_name": "search_space_validity",
      "step_number": 5,
      "message": "low (6) > high (5)",
      "vars_snapshot": {"low": 6, "high": 5, "mid": 5}
    }
  ],
  "misaligned_claims": [],
  "safe_explanation": null,
  "execution_time_ms": 187
}
```

**Response (Failure - Misaligned Claim)**:
```json
{
  "audit_status": false,
  "violated_invariants": [],
  "misaligned_claims": [
    {
      "claim_type": "behavior",
      "claim_text": "the search space is halved each iteration",
      "confidence": 0.9
    }
  ],
  "safe_explanation": null,
  "execution_time_ms": 312
}
```

**Error Response (Invalid Input)**:
```json
{
  "error": "Invalid Python syntax in student_code",
  "details": "SyntaxError: invalid syntax (line 3)"
}
```

## UI/UX Design

### React Frontend Layout

```
┌─────────────────────────────────────────────────────────┐
│  AI Code Mentor - Pedagogical Safety Layer             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────────┐  ┌──────────────────────┐   │
│  │  Student Code        │  │  AI Explanation      │   │
│  │  ┌────────────────┐  │  │  ┌────────────────┐  │   │
│  │  │                │  │  │  │                │  │   │
│  │  │  [Code Editor] │  │  │  │  [Text Area]   │  │   │
│  │  │                │  │  │  │                │  │   │
│  │  │                │  │  │  │                │  │   │
│  │  └────────────────┘  │  │  └────────────────┘  │   │
│  └──────────────────────┘  └──────────────────────┘   │
│                                                         │
│              [ Audit Explanation ]                      │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Audit Results                                  │   │
│  │  ┌───────────────────────────────────────────┐  │   │
│  │  │  Status: ✓ SAFE / ✗ UNSAFE               │  │   │
│  │  │                                           │  │   │
│  │  │  Violated Invariants: [list]             │  │   │
│  │  │  Misaligned Claims: [list]               │  │   │
│  │  │                                           │  │   │
│  │  │  Safe Explanation: [text if approved]    │  │   │
│  │  └───────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Component Structure**:
- `App.tsx`: Main application container
- `CodeInput.tsx`: Code editor component (using react-codemirror or textarea)
- `ExplanationInput.tsx`: Text area for AI explanation
- `AuditButton.tsx`: Submit button with loading state
- `AuditResults.tsx`: Display audit status and details
- `ViolationList.tsx`: Display invariant violations
- `ClaimList.tsx`: Display misaligned claims

**Styling with Tailwind**:
- Split-view layout using `grid grid-cols-2 gap-4`
- Syntax highlighting for code (optional: use Prism.js)
- Color coding: Green for safe, Red for unsafe
- Responsive design for mobile viewing


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Valid Request Acceptance

*For any* JSON payload containing non-empty `student_code` (valid Python syntax) and non-empty `ai_explanation` strings, the System should accept the request and process it (return 200 status or valid audit response).

**Validates: Requirements 1.1, 1.5**

### Property 2: Invalid Syntax Rejection

*For any* string that is not valid Python 3 syntax, when submitted as `student_code`, the System should return a 400 error indicating invalid Python code.

**Validates: Requirements 1.4**

### Property 3: Trace Generation Completeness

*For any* valid Python code implementing Binary Search, the Trace_Collector should return an ExecutionTrace containing variable states and control flow information for all test cases.

**Validates: Requirements 2.1, 2.2, 2.5**

### Property 4: Exception Capture

*For any* code that raises an exception during execution, the Trace_Collector should capture the exception and include it in the returned ExecutionTrace.

**Validates: Requirements 2.6**

### Property 5: Invariant Violation Detection

*For any* ExecutionTrace that violates Binary Search invariants (search space validity, midpoint calculation, monotonic reduction, or bounds integrity), the Invariant_Engine should detect and record the specific violations with step numbers.

**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

### Property 6: Invariant Result Structure

*For any* ExecutionTrace provided to the Invariant_Engine, the returned InvariantResult should contain a list of violated_invariants (empty if all invariants hold).

**Validates: Requirements 3.6**

### Property 7: Claim Structure Consistency

*For any* successful claim extraction from Bedrock, the Claim_Parser should return a list of claims where each claim has a claim_type and claim_text field.

**Validates: Requirements 4.3, 4.5**

### Property 8: Misalignment Detection

*For any* set of claims and an ExecutionTrace where at least one claim contradicts the trace evidence, the Alignment_Checker should mark those contradictory claims as misaligned.

**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

### Property 9: Alignment Result Structure

*For any* claims and ExecutionTrace provided to the Alignment_Checker, the returned AlignmentResult should contain a list of misaligned_claims (empty if all claims align with the trace).

**Validates: Requirements 5.5**

### Property 10: Audit Status Determination

*For any* audit request, the audit_status should be true if and only if there are zero violated_invariants and zero misaligned_claims.

**Validates: Requirements 6.1, 6.2**

### Property 11: Response Completeness

*For any* audit request, the System should return a JSON response containing all required fields: audit_status, violated_invariants, misaligned_claims, and safe_explanation (with safe_explanation populated only when audit_status is true).

**Validates: Requirements 6.3, 6.4, 6.5**

### Property 12: HTTP Status Code Correctness

*For any* request, the System should return appropriate HTTP status codes: 200 for successful processing, 400 for client errors (invalid input), and 500 for server errors.

**Validates: Requirements 6.6**

### Property 13: Request Independence (Statelessness)

*For any* sequence of audit requests, the result of each request should be independent of previous requests—processing the same input should always produce the same output regardless of request history.

**Validates: Requirements 8.1, 8.3**

## Error Handling

### Input Validation Errors

**Trigger**: Missing or empty fields, invalid Python syntax
**Response**: 400 Bad Request with descriptive error message
**Example**:
```json
{
  "error": "Invalid input",
  "details": "student_code field is required and cannot be empty"
}
```

### Code Execution Errors

**Trigger**: Timeout (>5s), memory limit exceeded, runtime exception
**Response**: Include error details in ExecutionTrace, continue with audit
**Behavior**: 
- Timeout → Return partial trace with timeout flag
- Exception → Capture in trace.exception field
- Memory limit → Terminate and return error trace

### External Service Errors

**Trigger**: Amazon Bedrock unavailable or returns error
**Response**: 500 Internal Server Error or degraded audit (skip claim checking)
**Fallback Strategy**: 
- Retry Bedrock call once with exponential backoff
- If still failing, return audit based only on invariant checking
- Log error for monitoring

### Invariant Violation Handling

**Trigger**: Code violates Binary Search invariants
**Response**: audit_status=false with detailed violation list
**Behavior**: Continue checking all invariants (don't short-circuit on first violation)

### Claim Misalignment Handling

**Trigger**: AI explanation claims contradict execution evidence
**Response**: audit_status=false with misaligned claims list
**Behavior**: Check all claims even if some are misaligned

## Testing Strategy

### Dual Testing Approach

The system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Example: Test that empty array input is handled correctly
- Example: Test that Bedrock API integration works with mock responses
- Example: Test UI components render correctly with sample data

**Property-Based Tests**: Verify universal properties across randomized inputs
- Generate random valid/invalid Python code
- Generate random execution traces with/without violations
- Generate random claims and verify alignment checking logic
- Minimum 100 iterations per property test

### Property-Based Testing Configuration

**Library Selection**: Use `hypothesis` for Python backend testing

**Test Configuration**:
```python
from hypothesis import given, settings
import hypothesis.strategies as st

@settings(max_examples=100)
@given(
    student_code=st.text(min_size=10, max_size=1000),
    ai_explanation=st.text(min_size=20, max_size=2000)
)
def test_property_1_valid_request_acceptance(student_code, ai_explanation):
    """
    Feature: ai-code-mentor, Property 1: Valid Request Acceptance
    For any JSON payload containing non-empty student_code (valid Python syntax) 
    and non-empty ai_explanation strings, the System should accept the request.
    """
    # Test implementation
```

**Tagging Convention**: Each property test must include a comment referencing the design property:
```python
# Feature: ai-code-mentor, Property {number}: {property_text}
```

### Test Coverage Requirements

**Backend (FastAPI)**:
- Unit tests for each component (Trace Collector, Invariant Engine, etc.)
- Property tests for all 13 correctness properties
- Integration tests for end-to-end API flow
- Mock tests for Bedrock integration

**Frontend (React)**:
- Unit tests for individual components
- Integration tests for user workflows
- Example tests for UI rendering with different audit results

**Security Testing**:
- Test subprocess isolation (no file system access, no network)
- Test timeout enforcement with infinite loops
- Test memory limit enforcement with large allocations
- Test code injection attempts (malicious code patterns)

### Test Data

**Binary Search Implementations**:
- Correct implementation (baseline)
- Off-by-one errors (boundary violations)
- Incorrect midpoint calculation
- Missing loop termination
- Array access out of bounds

**AI Explanations**:
- Accurate explanations (should pass audit)
- Explanations with false claims about invariants
- Explanations with incorrect behavior descriptions
- Vague explanations (edge case for claim extraction)

### Continuous Testing

- Run unit tests on every commit
- Run property tests nightly (due to longer execution time)
- Monitor Bedrock API costs and rate limits
- Track audit success/failure rates in production
