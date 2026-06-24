# Characterization Testing Workflow

Use this when behavior is unclear or risky.

## Step 1: Inventory behavior

List:

- Inputs
- Outputs
- Return values
- Database reads
- Database writes
- API calls
- File operations
- Email sends
- Logs
- Session changes
- ViewState changes
- Redirects
- Exceptions
- Configuration reads

## Step 2: Classify code

Mark each part as:

- Decision logic
- Orchestration
- Side effect
- Formatting/mapping
- Validation
- Error handling
- Infrastructure

## Step 3: Choose the first seam

Prefer seams in this order:

1. Pure extracted method
2. Wrapper around external service
3. Interface around dependency
4. Adapter around static helper
5. Sprout class for new behavior
6. Integration test around existing component
7. UI smoke test only when no lower seam is practical

## Step 4: Write characterization tests

Test names should say what currently happens.

Example:

```csharp
[Fact]
public void ProcessOrder_WhenCustomerEmailMissing_CurrentlySkipsEmailAndSavesPendingStatus()
{
    // Characterizes current behavior. Do not treat as desired behavior yet.
}
```

## Step 5: Refactor only after tests

After the current behavior is protected:

- Extract method
- Rename
- Move logic
- Introduce interface
- Reduce duplication
- Split orchestration from decisions

## Step 6: Re-run tests after every small step
