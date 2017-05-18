[![Platform](https://img.shields.io/badge/platform-ios%20%7C%20osx%20%7C%20tvos-lightgrey.svg)](https://github.com/AntonTheDev/JSONModelKit/)
[![Cocoapods Compatible](https://img.shields.io/badge/pod-v1.0.0-blue.svg)](https://cocoapods.org/)
[![Carthage compatible](https://img.shields.io/badge/Carthage-compatible-4BC51D.svg?style=flat)](https://github.com/Carthage/Carthage)
[![Build Status](https://travis-ci.org/AntonTheDev/JSONModelKit.svg?branch=dev)](https://travis-ci.org/AntonTheDev/JSONModelKit)
[![License](https://img.shields.io/badge/license-MIT-343434.svg)](https://github.com/AntonTheDev/JSONModelKit/)

JSONModelKit uses a JSON, or Plist, mapping file to generate flexible data models against API. JSONModelKit differs from other mapping frameworks by taking an API-centric focus by mapping a model's properties against dictionary's keys. Once the model definition is created, JSONModel kit automatically generate, and add the model files to the project ready to use.

The benefits to this approach ensures that the model continuously stays in sync with the API in a single place, which in return allows for the development effort to focus on using MVVM, and Protocol Oriented Programming paradigms for maximum flexibility in the development lifecycle.


## Features

- [X] Auto-Model Generation .json/.plists configuration files
- [X] Optional & Non-Optional Property Mapping:
	* String, Int, Double, Float, Bool, Array, Dictionary
	* Collections Types: Array, Dictionary
	* Structs, Enums, Closures, Tuples via Transformations
- [X] Supports Nested Types
- [X] Mapping Nested Values
- [X] Predefine Default Values
