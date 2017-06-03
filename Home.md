[![Cocoapods Compatible](https://img.shields.io/badge/pod-1.0.0-blue.svg)](https://cocoapods.org/)
[![Carthage compatible](https://img.shields.io/badge/Carthage-compatible-4BC51D.svg?style=flat)](https://github.com/Carthage/Carthage)
[![Build Status](https://travis-ci.org/AntonTheDev/JSONModelKit.svg?branch=dev)](https://travis-ci.org/AntonTheDev/JSONModelKit)
[![Platform](https://img.shields.io/badge/platform-ios%20%7C%20osx%20%7C%20tvos%20%7C%20watchos-lightgrey.svg)](https://github.com/AntonTheDev/JSONModelKit/)
[![License](https://img.shields.io/badge/license-MIT-343434.svg)](https://github.com/AntonTheDev/JSONModelKit/)


JSONModelKit is an API centric mapping framework that uses, JSON or Plist, mapping files to define a model against an arbitrary dictionary. At build time, the library will generate the model files based on the definitions, and add them to the project automatically, or update any existing files.

By reducing the focus on the model layer itself, and keeping it continuously in sync with an API response in a single place, we can now treat the model as just a "data bucket", and extend it as needed. It comes really handy when implementing MVVM as part of a project's architecture, as it basically reduces the model(s) to ingestible wrapper(s) around dictionary data.

## Features

- [X] Auto-Model Generation:
    * Define model using .json or .plists
    * Automatic import @ build time 
- [X] [Optional](https://github.com/AntonTheDev/JSONModelKit/wiki/Optional-Value-Types) & [Non-Optionals](https://github.com/AntonTheDev/JSONModelKit/wiki/Non-Optional-Value-Types) Property Mapping:
	* String, Int, Double, Float, Bool, Array, Dictionary
	* [Collection](https://github.com/AntonTheDev/JSONModelKit/wiki/Collection-Types) Types: Array, Dictionary
        * [Custom Transformations](https://github.com/AntonTheDev/JSONModelKit/wiki/Custom-Transformations) at parse time
        * [Structs](https://github.com/AntonTheDev/JSONModelKit/wiki/Struct-Transformations), [Enum](https://github.com/AntonTheDev/JSONModelKit/wiki/Enum-Transformations), [Closures](https://github.com/AntonTheDev/JSONModelKit/wiki/Closure-Transformations), [Tuples](https://github.com/AntonTheDev/JSONModelKit/wiki/Tuple-Transformations)
- [X] Supports Nested Types
- [X] [Nested Mapping](https://github.com/AntonTheDev/JSONModelKit/wiki/Nested-Mapping)
- [X] [Default Values](https://github.com/AntonTheDev/JSONModelKit/wiki/Default-Values)
- [X] Integrated Inheritance

## License

*JSONModelKit is released under the MIT license. See [License](https://github.com/AntonTheDev/JSONModelKit/blob/dev/LICENSE.md) for details.*