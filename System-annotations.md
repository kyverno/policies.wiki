These annotations are reserved for Kyverno system use:

* policies.kyverno.io/category
  * Category the policy fits in.

* policies.kyverno.io/minversion
  * Minimum version of Kyverno where this policy works.

* policies.kyverno.io/description
  * Description of the policy.

* policies.kyverno.io/autogen-controllers
  * Sets the Kubernetes controllers which should be applied to the rule. See the [documentation](https://kyverno.io/docs/writing-policies/autogen/) for details.