# Navigator and Stack system

## Navigator

The Navigator is a key component of the AvaloniaInside.Shell library that is responsible for handling navigation within an application. It provides a simple API for navigating between different pages or views in the application, and it manages the state of the navigation stack.

The Navigator works by using the registered routes defined in the NavigationRegistrar to match incoming requests to a specific NavigationNode. The Navigator then creates a NavigationChain based on the matched NavigationNode and adds it to the NavigationStack.

## Registrar

The NavigationRegistrar is responsible for registering the available routes and their corresponding NavigationNodes. The NavigationRegistrar is also responsible for creating and managing the hierarchy of NavigationNodes that represent different parts of the application.

The NavigationRegistrar provides a simple API for registering routes and their corresponding NavigationNodes, and it manages the state of the registered NavigationNodes.

## Navigation Node System

The Navigation Node System is the core of the AvaloniaInside.Shell library. It is responsible for defining and managing the hierarchy of NavigationNodes that represent different parts of the application.

NavigationNodes are objects that represent different parts of the application, such as a page or a view. Each NavigationNode has a unique identifier, a NavigationNodeType that defines its type, and a set of properties that define its behavior and appearance.

NavigationNodes can be organized into a hierarchy that reflects the structure of the application. For example, a NavigationNode representing a home page might have child nodes representing different sections of the site.

## Navigation Stack

The NavigationStack is a data structure that is used by the Navigator to keep track of the user's navigation history. It is implemented as a stack, with each NavigationChain representing a single navigation step.

NavigationChains are created by the Navigator based on the NavigationNodes that match incoming requests. Each NavigationChain contains information about the NavigationNode, the type of navigation, and the URI that was used to make the request.

The NavigationStack provides a simple API for adding and removing NavigationChains, and it allows the Navigator to easily navigate back and forth through the user's history.
