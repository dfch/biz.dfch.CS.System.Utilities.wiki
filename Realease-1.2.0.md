# Release 1.2.0

## Breaking Changes
* [`IODataEndpoint`](../blob/1.2.0/src/biz.dfch.CS.System.Utilities/Contracts/Endpoint/IODataEndpoint.cs) now contains a new method `GetVersion()`
    Implement this method to align with the interface.
* [`IODataEndpointData`](../blob/1.2.0/src/biz.dfch.CS.System.Utilities/Contracts/Endpoint/IODataEndpointData.cs) now contains an additional property `Priority`
    Implement this property to align with the interface or leave it blank to have a default priority of `0` (which is the lowest priority)
