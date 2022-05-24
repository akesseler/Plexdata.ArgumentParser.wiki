# RequiredViolationException Class
 

The exception is always thrown as soon as a violation of required rules take place.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">System.Exception</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.systemexception" target="_blank">System.SystemException</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="c9f48a2b-cf6e-b6af-9e4e-8859408ed730">Plexdata.ArgumentParser.Exceptions.ArgumentParserException</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Plexdata.ArgumentParser.Exceptions.RequiredViolationException<br />
**Namespace:**&nbsp;<a href="96d4592d-9acc-80c3-12ce-fdab6e7ad4b2">Plexdata.ArgumentParser.Exceptions</a><br />**Assembly:**&nbsp;Plexdata.ArgumentParser.NET (in Plexdata.ArgumentParser.NET.dll) Version: 1.0.7

## Syntax

**C#**<br />
``` C#
public class RequiredViolationException : ArgumentParserException
```

The RequiredViolationException type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b23f7139-f2af-6ebe-fe90-c6f64f165b2c">RequiredViolationException(String)</a></td><td>
The constructor with message argument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="79c3e9d4-7eb2-95fa-e07d-6a8a2bec075e">RequiredViolationException(String, String)</a></td><td>
The constructor with parameter and message arguments.</td></tr></table>&nbsp;
<a href="#requiredviolationexception-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.data#System_Exception_Data" target="_blank">Data</a></td><td>
Gets a collection of key/value pairs that provide additional user-defined information about the exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.helplink#System_Exception_HelpLink" target="_blank">HelpLink</a></td><td>
Gets or sets a link to the help file associated with this exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.hresult#System_Exception_HResult" target="_blank">HResult</a></td><td>
Gets or sets HRESULT, a coded numerical value that is assigned to a specific exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.innerexception#System_Exception_InnerException" target="_blank">InnerException</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a> instance that caused the current exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>IPForWatsonBuckets</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>IsTransient</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.message#System_Exception_Message" target="_blank">Message</a></td><td>
Gets a message that describes the current exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="b547f796-df44-83af-3cb6-3c6adf760fdc">Parameter</a></td><td>
Gets the name of parameter, or an empty string if unused.
 (Inherited from <a href="c9f48a2b-cf6e-b6af-9e4e-8859408ed730">ArgumentParserException</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>RemoteStackTrace</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.source#System_Exception_Source" target="_blank">Source</a></td><td>
Gets or sets the name of the application or the object that causes the error.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.stacktrace#System_Exception_StackTrace" target="_blank">StackTrace</a></td><td>
Gets a string representation of the immediate frames on the call stack.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.targetsite#System_Exception_TargetSite" target="_blank">TargetSite</a></td><td>
Gets the method that throws the current exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>WatsonBuckets</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr></table>&nbsp;
<a href="#requiredviolationexception-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>AddExceptionDataForRestrictedErrorInfo</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>DeepCopyDynamicMethods</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>DeepCopyStackTrace</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.getbaseexception#System_Exception_GetBaseException" target="_blank">GetBaseException</a></td><td>
When overridden in a derived class, returns the <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a> that is the root cause of one or more subsequent exceptions.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.getobjectdata#System_Exception_GetObjectData_System_Runtime_Serialization_SerializationInfo_System_Runtime_Serialization_StreamingContext_" target="_blank">GetObjectData</a></td><td>
When overridden in a derived class, sets the <a href="https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo" target="_blank">SerializationInfo</a> with information about the exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>GetStackTracesDeepCopy</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.gettype#System_Exception_GetType" target="_blank">GetType</a></td><td>
Gets the runtime type of the current instance.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>InternalPreserveStackTrace</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>InternalToString</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>PrepForRemoting</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>RestoreExceptionDispatchInfo</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>SetErrorCode</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.tostring#System_Exception_ToString" target="_blank">ToString</a></td><td>
Creates and returns a string representation of the current exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>TryGetRestrictedLanguageErrorObject</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr></table>&nbsp;
<a href="#requiredviolationexception-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.exception.serializeobjectstate" target="_blank">SerializeObjectState</a></td><td>
Occurs when an exception is serialized to create an exception state object that contains serialized data about the exception.
 (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr></table>&nbsp;
<a href="#requiredviolationexception-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>_HResult</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>_message</td><td> (Inherited from <a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a>.)</td></tr></table>&nbsp;
<a href="#requiredviolationexception-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e4e40546-49f6-ac7d-8220-2c9f8e8ff3d4">Stringify</a></td><td>
This method is actually a bonus functionality that might be used to convert all public read/writable properties of an object into its string representation. Such a string representation might perhaps be used for debug purposes.
 (Defined by <a href="67d2315e-5cfa-6911-2b3a-5ae2fe32313b">ArgumentComposer</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="ef556470-4ef8-183e-819f-5069db9f9167">ThrowArgumentParserException</a></td><td>
Throws an argument parser exception.
 (Defined by <a href="6e92bc92-9bb5-cb80-3b56-68d241bd78e5">ValidationExtension</a>.)</td></tr></table>&nbsp;
<a href="#requiredviolationexception-class">Back to Top</a>

## Remarks
The exception is always thrown as soon as a violation of required rules take place. Such a rule is for example when one of the required parameters is missing.

## See Also


#### Reference
<a href="96d4592d-9acc-80c3-12ce-fdab6e7ad4b2">Plexdata.ArgumentParser.Exceptions Namespace</a><br />