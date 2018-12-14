Activity Loaders are visual animation of an app loading content. A single visual indicator should be used to represent each type of operation. For example, a refresh operation should display either a refresh bar or an activity circle, but not both.

* **Determinate** activity loaders display how long an operation will take.
* **Indeterminate** activity loaders visualize an unspecified wait time.

When activity loaders are determinate they indicate how long an operation will take when the percentage complete is detectable. When activity loaders are indeterminate they request that the user wait while something finishes when it’s not necessary to indicate how long it will take. Both linear and circular activity loaders may be either determinate or indeterminate.