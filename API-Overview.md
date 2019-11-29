At the heart of ExtendedXmlSerializer's configuration is a fluent API. Example:

``` csharp
    IExtendedXmlSerializer serializer = new ConfigurationContainer()
        .UseEncryptionAlgorithm(new CustomEncryption())
        .Type<Person>() // Configuration of Person class
            .Member(p => p.Password) // First member
                .Name("P")
                .Encrypt()
            .Member(p => p.Name) // Second member
                .Name("T")
        .Type<TestClass>() // Configuration of another class
            .CustomSerializer(new TestClassSerializer())
        .Create();
```

As such, there are three primary components that you will work with to configure ExtendedXmlSerializer:

- `ConfigurationContainer`
- `TypeConfiguration<T>`
- `MemberConfiguration<T, TMember>`

## ConfigurationContainer
TBD

## TypeConfiguration
TBD

## MemberConfiguration
TBD