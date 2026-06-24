# Characterization Test Template

```csharp
using Xunit;

public class CurrentBehaviorTests
{
    [Fact]
    public void MethodName_WhenCondition_CurrentlyDoesObservedBehavior()
    {
        // Arrange
        // Create the minimum input needed to trigger the current behavior.

        // Act
        // Execute the current code path or extracted seam.

        // Assert
        // Assert what the system currently does.
        // Do not assert what you wish it did.
    }
}
```

## Naming pattern

```text
MethodOrFlow_WhenCondition_CurrentlyExpectedObservedBehavior
```

Examples:

```text
SubmitButton_Click_WhenCustomerIsInactive_CurrentlyShowsInactiveMessage
ProcessVendorFile_WhenAmountIsZero_CurrentlySkipsDatabaseUpdate
SendNotice_WhenEmailMissing_CurrentlyLogsWarningAndDoesNotSend
```
