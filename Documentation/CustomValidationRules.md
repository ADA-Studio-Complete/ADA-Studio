# The Custom Validation Rules feature is very new and I haven't had time to tweak my documentation builder PowerShell script to account for it. Here is rundown of its features and usage.

## Category

`Category` is organizational metadata. It groups rules in the interface and reports, making related checks easier to find.

Examples:

- `Structure`: BOC/EOC pairing and page structure
- `Content`: Empty pages or missing objects
- `Resources`: Duplicate or missing resource definitions
- `Custom`: Rules that do not fit a standard category

Category does not affect validation behavior.

## Condition Type

`ConditionType` determines the validation logic and which additional fields become relevant.

| Selection | Meaning | Other fields used |
|---|---|---|
| `FieldPresence` | The target field must exist | Target Structured Field |
| `FieldAbsence` | The target field must not exist | Target Structured Field |
| `ValueEquals` | A target property must equal a specified value | Target Structured Field, Target Property, `ConditionValue` |
| `ValueGreaterThan` | A target property must be greater than a specified value | Target Structured Field, Target Property, `ConditionValue` |
| `ValueLessThan` | A target property must be less than a specified value | Target Structured Field, Target Property, `ConditionValue` |
| `PatternMatch` | A target property must match a regular expression | Target Structured Field, Target Property, `RegexPattern` |
| `CountRange` | The target field or property count must fall within a range | Target Structured Field, Target Property, `MinValue`, `MaxValue` |
| `DuplicateDetection` | The target property must not contain duplicate values | Target Structured Field, Target Property |
| `Custom` | The rule uses advanced application-specific logic, AKA, nothing is coded for it yet | Target Structured Field, `ConditionValue` |

`Custom` currently requires `ConditionValue`, but the model does not itself describe or execute the custom logic.

## Target Structured Field

`TargetStructuredField` identifies the AFP structured field or record category that the rule examines.

For example:

- `BPG`: Begin Page
- `BOC`: Begin Object Container
- `EOC`: End Object Container
- `BRS`: Begin Resource
- `BAG`: Begin Active Environment Group
- `MCF`: Map Coded Font
- `PTX`: Presentation Text
- Values should match the AFP field names recognized by the application.

This field is required for every rule. A `FieldPresence` rule targeting `BPG`, for example, reports when no Begin Page field is found.

## Target Property

`TargetProperty` identifies an attribute or measurement within or associated with the target field.

It is required for property-based conditions, such as:

- `ValueEquals`
- `ValueGreaterThan`
- `ValueLessThan`
- `PatternMatch`
- `CountRange`
- `DuplicateDetection`

Examples include:

- `GroupName`
- `Length`
- `ChildCount`
- `ResourceName`

For `DuplicateDetection`, `TargetProperty = "ResourceName"` means the application compares resource names and reports repeated values. For `CountRange` with `TargetStructuredField = "BPG"` and `TargetProperty = "ChildCount"`, `MinValue` and `MaxValue` control the permitted page content count.

## Additional Conditional Fields

The following fields also determine how the rule behaves:

- `ConditionValue`: Required for `ValueEquals`, `ValueGreaterThan`, `ValueLessThan`, and `Custom`.
- `RegexPattern`: Required for `PatternMatch`.
- `MinValue` and `MaxValue`: Both required for `CountRange`.
- `Severity`: Determines whether a violation is `Info`, `Warning`, or `Error`.
- `Enabled`: Disables the rule without deleting it.
- `Name`: Required by `Validate()` and identifies the rule.
- `Description`: Documents the rule's purpose.
- `FailureMessage`: Displayed when the rule is violated.
- `SuccessMessage`: Available for successful validation feedback.
- `TargetStructuredField`: Required for every rule.
- `TargetProperty`: Used only when the selected condition examines a property or count.

## Example Configuration

**No Empty Pages**

- `Category`: `Content`
- `ConditionType`: `CountRange`
- `TargetStructuredField`: `BPG`
- `TargetProperty`: `ChildCount`
- `MinValue`: `1`
- `MaxValue`: `10000`
- `Severity`: `Warning`
- `Enabled`: `true`
- `FailureMessage`: `Page has no content`

**Duplicate Resource Names**

- `Category`: `Resources`
- `ConditionType`: `DuplicateDetection`
- `TargetStructuredField`: `BRS`
- `TargetProperty`: `ResourceName`
- `Severity`: `Warning`
- `Enabled`: `true`
- `FailureMessage`: `Duplicate resource name detected`

**Begin/End Object Pairing**

- `Category`: `Structure`
- `ConditionType`: `Custom`
- `TargetStructuredField`: `BOC`
- `ConditionValue`: Contains the custom pairing expression or implementation identifier
- `Severity`: `Error`
- `Enabled`: `true`
- `FailureMessage`: `Unmatched Begin Object Container found`

The model does not currently validate `TargetProperty` for property-dependent conditions or compare `MinValue` against `MaxValue`. Those would be useful additional validation checks before a rule is saved or executed.
