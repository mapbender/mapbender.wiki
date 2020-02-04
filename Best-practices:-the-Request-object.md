The `Request` object captures form data, query parameters and so forth pertaining to a server interaction.

Due to sub-request concepts, there is not really "the" request in a running application.

## Retrieval from service container
Looking for the `request` in the service container has thus been deprecated since Symfony 2.4 and is an error starting with Symfony 3. Instead, you may use the `request_stack` service and grab the currently handled request off the top.

Before:
```
# Symfony 2.x only
$request = $this->container->get('request');
```
After
```
# Symfony 2, 3, 4, 5
$request = $this->container->get('request_stack')->getCurrentRequest();
```

## Injection instead of retrieval
Even as of Symfony 2.0, the current request is passed automatically to controller actions with a correctly type-hinted method signature. It has never been necessary to retrieve the request in any other way within the scope of a controller action.

Starting with Mapbender 3.0.8-beta1, this injected Request object is also passed along to Element classes with http interactions. This required a new API method `handleHttpRequest` on the Element.

You can support both old and new Mapbender versions with a simple bridge implementation. Move the entire request handling logic into handleHttpRequest, and reduce httpAction to request retrieval plus forwarding to handleHttpRequest. See [the related Digitizer change](https://github.com/mapbender/mapbender-digitizer/commit/430e92ec35d3821612c5b77fca598b3476a32184) for a working example.

If you are only concerned about support for current Mapbender versions, implement only the `handleHttpRequest` method.