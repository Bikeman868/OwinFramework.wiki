[[Presentation]] [[middleware]] must implement `IMiddleware<IPresentation>` to signal to the [[pipeline builder]] that it provides a [[presentation]] mechanism. Any [[middleware]] that specifies `.RunAfter<IPresentation>()` will be added to the OWIN pipeline after the [[middleware]] that implements `IMiddleware<IPresentation>` ensuring that the [[presentation]] mechanism is available to [[middleware]] that depends on it.

The methods and properties of the `IPresentation` interface are fully described in the XML documentation comments. Please use the Intellisense system in Visual Studio to access this documentation.

The [[example usage]] project in the source code has sample source code that implements the `IPresentation` interface.

