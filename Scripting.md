### Using SameAs-Lite from within other scripts



### Using Stores

$store->assertPair('crisps', 'potato chips'); Create a relationship

$store->querySymbol('crisps'); Looks up all equivilent symbols. Returns ['crisps', 'potato chips']

$store->getCanon('potato chips'); Gets the canon for the symbol. Canons are created when a pair is asserted and neither of the symbols are in the store, and the first symbol is used as the canon. Returns 'crisps'

$store->removeSymbol('potato chips'); Removes that symbol from the store.

### Using the WebApp

These stores can be used by themselves and accessed directly. However sameAs Lite also comes with a WebApp that can be used to provide a RESTful API and HTML interface to interact with the store. The WebApp uses Slim for routing.

To use the WebApp create a new \SameAsLite\WebApp object, passing in an array of options.

"Options described here"
Stores can then be added to the app using the addDataset function:

$app->addDataset($store);
Finally, run the app using run().

$app->run();
A full example can be found in examples/manual.php

### Extending SameAs-Lite with new stores

All Stores bundled with sameAs Lite are in the \SameAsLite\Store namespace and all take a name for the store and an array of options. For MySQL these options are:

[
  'username' => <string>,
  'password' => <string>,
  'dbName' => <string, default=sameAsLite>,
  'host' => <string default=localhost>,
  'port' => <int, optional>,
  'charset' => <string, optional>
]
TODO: Needs some more help here, so that it works better out of the box (such as username/password).

For other Store options please see the documentation.
