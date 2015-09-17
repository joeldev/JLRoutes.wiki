#### JLRoutes 2.0 is a major release with API-breaking changes. Here's what you need to know:

##### General
* Xcode 7 is now required for building JLRoutes
* Minimum iOS deployment target is now set to iOS 7
* All APIs now make use of nullability annotations and generics (where applicable).
* Updated unit testing bundle to no longer use deprecated technology

##### API-breaking changes
* `+[JLRoutes globalRoutes]` has been renamed to `+[JLRoutes defaultRoutes]`
* The JLRoute constants used as the keys in the handler block parameter dictionary have been changed to no longer have a `k` at the start of them. For example, `kJLRoutePatternKey` is now `JLRoutePatternKey`.
* The class method variants of the routing methods are gone. All routing are instance methods. The expected way to use them is now through the `+[JLRoutes defaultRoutes]` singleton.
   - For example, `+[JLRoutes addRoute:handler]`
   - is now:
   - `+[[JLRoutes defaultRoutes] addRoute:handler:]`
   - This is to reduce the confusion of every method being duplicated twice. The theoretical convenience of not having to use defaultRoutes does not outweigh the burden of duplicating everything.