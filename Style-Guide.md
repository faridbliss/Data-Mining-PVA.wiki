## Files Without header

Valid:
```swift
import UIKit

final class HomeScreenViewController: UIViewController{
```

Invalid:
```swift
//
//  HomeScreenViewController.swift
//  HomeModule
//
//  Created by Developer W on 14/01/2022.
//  Copyright © 2022 Bliss Applications. All rights reserved.
//

import UIKit

final class HomeScreenViewController: UIViewController {

```

## Implicit Return

Do not use implicit return

Valid:
```swift
var foo: String {
    return "foo"
}

func bar() -> String {
    return "bar"
}
```

Invalid:
```swift
var foo: String {
    "foo"
}

func bar() -> String {
    "bar"
}
```

## self

Do not use `self.` unless needed

Valid:
```swift
func doSomething() {
    delegate?.isLoading = true
    
    api.request { [weak self] result in
        guard let self = self else { return }
        self.delegate?.isLoading = true
    }
}
```

Invalid:
```swift
func doSomething() {
    self.delegate?.isLoading = true
    
    self.api.request { [weak self] result in
        guard let self = self else { return }
        self.delegate?.isLoading = true
    }
}
```

## Line Breaks

Aim to break lines to divide the code in meaningful logic blocks, avoiding unnecessary line breaks

Valid:
```swift
func foo() {
    firstFunction()
    
    if something {
        doSomething()
    } else {
        doAnotherThing()
    }
}

func doSomething() {
    switch someEnum {
    case .foo:
        print("foo")
    case .bar:
        print("bar")
    }
}

func doAnotherThing() {
    let configuration = Configuration()
    object.configure(configuration)
    
    functionNotRelatedToObject()
}
```

Invalid:
```swift
func foo() {
    
    firstFunction()
    
    if something {
        
        doSomething()
    } else {
        
        doAnotherThing()
    }
    
}

func doSomething() {
    
    switch someEnum {
    case .foo:
        
        print("foo")
        
    case .bar:
        
        print("bar")
    }
    
}

func doAnotherThing() {
    
    let configuration = Configuration()
    
    object.configure(configuration)
    
    functionNotRelatedToObject()
    
}
```

## Protocol Naming

When creating a `protocol`, use `Interface` instead of `Protocol` as suffix if needed

Valid:
```swift
protocol FooDataSourceInterface {}
```
```swift
// Does not need Interface as suffix on name
protocol Decodable {}
```

Invalid:
```swift
protocol FooDataSourceProtocol {}
```

## Typealias

Avoid usage of typealias to make code clearer

Valid:
```swift
func foo(completion: (A?, B?) -> Void) {}
```

Invalid:
```swift
typealias FooCompletion = (A?, B?) -> Void

func foo(completion: FooCompletion) {}
```

## NOT operator

Always prefer to use `!` instead of `== false`. [Swift may take a long time](https://forums.swift.org/t/boolean-comparison-causes-extremely-slow-compilation/41609) to type-check `== false` when compiling

Valid:
```swift
if !isValid {
    // code
}

if let isValid = object?.isValid, !isValid {
    // code
}
```

Invalid
```swift
if isValid == false {
    // code
}

if object?.isValid == false {
    // code
}
```

## Variable and Function grouping

On `protocol`s and `class`/`struct`s, variables should be grouped first from functions

Valid:
```swift
protocol Worker {
    var name: String { get }
    var email: String? { get }
    
    func saveName(_ name: String)
    func saveEmail(_ email: String?)
}
```

Invalid:
```swift
protocol Worker {
    var name: String { get }
    func saveName(_ name: String)
    
    var email: String? { get }
    func saveEmail(_ email: String?)
}
```

## Guard with multiple conditions

On `guard`s with multiple conditions and line breaks, use this indentation

Valid:
```swift
guard
    conditionA,
    conditionB,
    conditionC
else {
    return
}
```

Invalid:
```swift
guard conditionA,
      conditionB,
      conditionC else {
          return
      }
```

## Function with multiple parameters indentation

Break lines on function declarations/calls when:
* Function has 3 or more parameters
* Function has 2 parameters that are very big (things like nested Structures, Completions, etc)

Valid:
Declaring a function
```swift
func foo(
    parameterA: String,
    parameterB: String,
    parameterC: String,
    parameterD: String
) {
   
}
```

```swift
func foo(
    parameterA: String,
    completion: @escaping (Result<(WishlistSet, [WishlistSetItem]), FPSCommerceAPIError>) -> Void
) {
   
}
```

Calling a function
```swift
object.foo(
    parameterA: "a",
    parameterB: "b",
    parameterC: "c",
    parameterD: "d"
)
```

Array with several elements
```swift
let array = [
    1,
    2,
    3,
    4
]
```

Calling a function with an array with several elements
```swift
object.doSomething(
    array: [
        1,
        2,
        3,
        4
    ],
    param: "string"
)
```

Initializing a class
```swift
SomeClass(
    paramA: "a",
    paramB: "b",
    paramC: "c"
)
```

Calling a function passing a parameter that initializes a class
```swift
object.doSomething(
    object: SomeClass(
        paramA: "a",
        paramB: "b",
        paramC: "c"
    ),
    param: "string"
)
```

Invalid:
```swift
func foo(parameterA: String, parameterB: String, parameterC: String, parameterD: String) {

}
```

```swift
func foo(parameterA: String,
         parameterB: String,
         parameterC: String,
         parameterD: String) {

}
```

## Prefix naming convention

`FPS`/`MAT` prefixes should only be used on module names, if it makes sense

## Variable/Constant declaration alignment

Variables/constants should be aligned to the left

Valid:
```swift
private enum Constants {
    static let horizontalMargin: CGFloat = 16
    static let verticalMargin: CGFloat = 12
    static let emptyComponentHeight: CGFloat = 150
}
```

Invalid:
```swift
private enum Constants {
    static let horizontalMargin: CGFloat            = 16
    static let verticalMargin: CGFloat              = 12
    static let emptyComponentHeight: CGFloat        = 150
}
```

## StackView `addArrangedSubviews`

`addArrangedSubviews` should not be called on `StackView` declaration. Prefer to call it on `addSubviews()`

Valid:
```swift
private func addSubviews() {
    stackView.addArrangedSubviews([
        view1,
        view2
    ])
}
```

Invalid:
```swift
private lazy var stackView: UIStackView = {
    let stackView = UIStackView()
    stackView.addArrangedSubviews([
        view1,
        view2
    ])
    return stackView
}()
```

## Strings Uppercase

Prefer declaring the string Uppercased directly in `.strings` file instead of using `uppercased` function.

Valid:
```swift
"StringKey.Title" = "TITLE";

StringKey.title
```

Invalid:
```swift
"StringKey.Title" = "Title";

StringKey.title.uppercased()
```
## if-nested, Avoid
unless needed

Valid:
```swift
if something { return }
if something { return }
```

Invalid:
```swift
if something {
 if something {
  }
}
```