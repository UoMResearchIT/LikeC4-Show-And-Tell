# Main Demo

## Overview

This lesson is a walkthrough that creates a LikeC4 diagram from the ground up.

## Scenario 

The stack we will draw is a typical web application, sat on a private, internal virtual machine.

It is accessed by users through an enterprise authentication stack which sits on a centrally managed server.

## Learning Objectives

- Create a basic LikeC4 specification and model
- Add people, systems, containers, and relationships
- Create navigable views across multiple files
- Apply basic styling to improve readability

## Prerequisites

- A LikeC4 environment ready to run the demo 

## Lesson

This lesson is written as a sequence of small changes. 
Each step shows the change to make, rather than repeating the full file every time. 
Steps tagged as `Important` are non-code changes that you should make (e.g. creating a file).

You should view the diagram after each step to see how the changes affect the visualisation. 
You can also explore the diagram in the viewer to see how the relationships and views work.

## Step 1: Create `context.c4`

> [!IMPORTANT]
> Create a new file called `context.c4`.

This will become the top-level model for the demo.

## Step 2: Define the Specification

Start by defining the types of elements we want to use.

```diff
# context.c4
+ specification {
+   element person
+   element context
+   element container
+   element component
+ }
```

This defines the vocabulary for the rest of our diagram.

## Step 3: Add the First Model Elements

Now we can start making our diagram! 

Let's add a user and two top-level systems to the model.

```diff
# context.c4
   element container
   element component
 }
+
+ model {
+   user = person 'Sir User'
+   spuc = context 'SPUC' 'Space Purple Unicorn Counter'
+   auth = context 'Authentication' 'Enterprises authentication layer'
+ }
```

Great! Now we have some boxes, but there is no information about how they relate to one another...

## Step 4: Add the First Relationships

Let's add some links between the user, authentication system, and main application.

```diff
# context.c4
  user = person 'Sir User'
  spuc = context 'SPUC' 'Space Purple Unicorn Counter'
  auth = context 'Authentication' 'Our enterprise\'s authentication layer'
+
+ user -> auth
+ auth -> spuc
}
```

This connects the model, but the relationships are still fairly vague.

## Step 5: Add Labels to the Relationships

Replace the plain links with more descriptive relationships.

```diff
# context.c4
  spuc = context 'SPUC' 'Space Purple Unicorn Counter'
  auth = context 'Authentication' 'Our enterprise\'s authentication layer'

- user -> auth
- auth -> spuc
+ user -> auth 'Requests web UI'
+ auth -> spuc 'Forwards web UI request'
}
```

This makes the diagram more useful to readers who do not already know the system.

## Step 6: Create `auth.c4`

Let's start to flesh out some of the systems, focusing on the `auth` stack first.

We could continue in one file, but this gets messy quickly. 

![Important] Create a second file called `auth.c4` and extend the `auth` element there.

```diff
# auth.c4
+ model {
+   extend auth {
+     proxy = container 'Nginx' 'Reverse Proxy'
+   }
+ }
```

You will notice that nothing has changed yet, this is because we have not yet created a view.

## Step 7: Add a View for `auth`

The first diagram we viewed is an automatically created default view that shows all top-level elements. 

Now we need to start creating explicit views to show the nested structure.

Add an explicit view so the nested `auth` containers can be explored.

```diff
# auth.c4
     proxy = container 'Nginx' 'Reverse Proxy'
  }
}
+ views {
+   view of auth {
+     include *
+   }
+ }
```

The change you can see is fairly subtle, you can now use the magnifying glass to navigate into `auth` and see the new `proxy` container. 

This is a powerful feature of LikeC4, you can create as many views as you like across multiple files, and the viewer will stitch them together into a single navigable diagram. 

## Step 8: Add More `auth` Containers

Add two more containers inside `auth`.

```diff
+ ldap = container 'LDAP' 'Authentication Provider'
+ user_db = container 'User Database'
```

The structure is now richer, but there are still no relationships between these containers.

## Step 9: Connect the `auth` Containers

Add relationships inside the `auth` model.

```diff
+ proxy -> ldap 'Request user verification'
+ ldap -> user_db 'Query user database'
```

This is enough for an architecture diagram. 
There is no need to add every return path here, because we are still modelling structure rather than a full interaction flow.

## Step 10: Point Relationships at the Real Container

The top-level model currently shows the user talking to `auth`, but in practice the request enters via the proxy. Update the relationships to point to the actual container.

```diff
- user -> auth 'Requests web UI'
+ user -> auth.proxy 'Requests web UI'
- auth -> spuc 'Forwards web UI request'
+ auth.proxy -> spuc 'Forwards web UI request'
```

This makes the diagram more precise and also improves navigation between views.

## Step 11: Extend `spuc` in Its Own File

Repeat the same pattern for the `spuc` context by extending it with containers and a view.

![Important] Create a file `spuc.c4`

```diff
+ model {
+   extend spuc {
+     container SPUCSVi 'SPUCSVi' 'The SPUC Super Visualiser'
+     container SPUC 'SPUC' 'SPUC Backend'
+
+     SPUCSVi -> SPUC 'API calls'
+   }
+ }
+ views {
+   view of spuc {
+     include *
+   }
+ }
```

## Step 12: Point the Link to the Frontend Container

Now that `spuc` has its own internal structure, route the incoming relationship to the correct nested element.

```diff
- auth.proxy -> spuc 'Forwards web UI request'
+ auth.proxy -> spuc.SPUCSVi 'Forwards web UI request'
```

This is the point where the model starts to feel like a true navigable C4 diagram rather than a set of disconnected boxes.

## Step 13: Add Simple Global Styling

So far the diagram is fairly plain, this makes it harder to understand and also less engaging.

Return to `context.c4` and make the top-level element types easier to read visually.

```diff
- element.person
+ element person {
+   style {
+     shape person
+     color red
+   }
+ }
```

```diff
- element.container
+ element.container { style { color green } }
```

The exact colours can be changed later. 

For now, the goal is just to show that styling can be applied centrally and helps users to navigate the diagram.

## Step 14: Add an Icon and Storage Shape in `auth.c4`

Now refine two of the `auth` containers so the diagram communicates a little more meaning visually.

```diff
- proxy = container 'Nginx' 'Reverse Proxy'
+ proxy = container {
+   title 'Nginx'
+   description 'Reverse Proxy'
+   icon tech:nginx
+ }
```

```diff
- user_db = container 'User Database'
+ user_db = container {
+   title 'User Database'
+   style {
+     shape storage
+   }
+ }
```

This adds a recognisable icon for the proxy and makes the database read more clearly as storage.

## Step 15: Review the Result

At this point you should have:

- a top-level context view
- an explorable `auth` view
- an explorable `spuc` view
- labelled relationships between the main parts of the system
- a small amount of visual styling

The next lesson builds on this model by adding a dynamic view to show how the data flows through the system.

## Next Lesson

Continue to [Data flows](02-dataflows.md).
