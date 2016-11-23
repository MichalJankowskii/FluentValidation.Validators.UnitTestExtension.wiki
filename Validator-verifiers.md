#Validator verifiers
Validator verifiers are classes that are being uses to check configuration of validators.
You can use one of following validator verifiers:
- `TypeValidatorVerifier`
- `ComparisonValidatorVerifier`
- `LengthValidatorVerifier`
- `ChildValidatorVerifier`
- `ChildCollectionValidatorVerifier`
- `CustomVerifier`

##TypeValidatorVerifier
This is one of the simplest verifiers. It checks only one thing - correctness of validator type. It can be uses will all validators that implements interface `IPropertyValidator`.
In most cases you will check following validators:
- NotNull Validator
- NotEmpty Validator
- Email Validator

Example:
```csharp
// Rule
RuleFor(person => person.FirstName).NotNull()

// Direct usage
new TypeValidatorVerifier<NotNullValidator>()

// Usage in unit test
personValidator.ShouldHaveRules(x => x.FirstName,
	BaseVerifiersSetComposer.Build()
		.AddPropertyValidatorVerifier<NotNullValidator>()
		.Create());
```

##ComparisonValidatorVerifier
This validator checks two things:
- type of validator with one value to compare
- correctness of specified comparison value

It can be used with all validators that implements `IComparisonValidator` interface.

In most cases you will check following validators:
- NotEqual Validator
- Equal Validator
- Less Than Validator
- Less Than Or Equal Validator
- Greater Than Validator
- Greater Than Or Equal Validator


Example:
```csharp
// Rule
RuleFor(person => person.HeightInCentimeters).LessThanOrEqualTo(250);

// Direct usage
new ComparisonValidatorVerifier<LessThanOrEqualValidator>(250)

// Veryfication in unit test
personValidator.ShouldHaveRules(x => x.HeightInCentimeters,
	BaseVerifiersSetComposer.Build()
        .AddPropertyValidatorVerifier<LessThanOrEqualValidator>(250)
        .Create());
```

##LengthValidatorVerifier
It verifies correctness of `LenghtValidator` configuration. It means that in unit test following values will be checked:
- type of validator
- value of minimum length
- value of maximum length

It can be used with all validators that implements `ILengthValidator` interface.

In most cases you will check following validators:
- Length Validator

Example:
```csharp
// Rule
RuleFor(person => person.FirstName).Length(0, 20);

// Direct usage
new LengthValidator(0, 20);

// Veryfication in unit test
personValidator.ShouldHaveRules(x => x.FirstName,
	BaseVerifiersSetComposer.Build()
		.AddPropertyValidatorVerifier<LengthValidator>(0, 20)
        .Create());
```

##ChildValidatorVerifier

##ChildCollectionValidatorVerifier

##CustomVerifier
This is quite different verifier. It does not check anything. It is used as dummy verifier. In this framework number of added validators is being also check you need to use `CustomVerifier` each time when used validator is not supported by this framework. In most cases you will use this when you will be using your own custom validators. Please remember that you will need to test those custom validators separately or add extension to this framework.

Example:
```csharp
// Rule
RuleFor(person => person.FirstName).NotNull().CustomValidator().Length(0, 20);

// Direct usage
new CustomVerifier();

// Veryfication in unit test
personValidator.ShouldHaveRules(x => x.FirstName,
	BaseVerifiersSetComposer.Build()
    	.AddPropertyValidatorVerifier<NotNullValidator>()
        .AddCustomVerifier()
        .AddPropertyValidatorVerifier<LengthValidator>(0, 20)
        .Create());
```
