# Data Flows

## Overview

This lesson extends the main LikeC4 model with a dynamic view so you can show how requests and responses move through the system.

## Learning Objectives

- Create a dynamic view in LikeC4
- Represent a request path across multiple containers
- Improve flow readability by adding boundaries and sequence-style views

## Lesson

This lesson builds directly on the model created in [Main demo](01-main-demo.md).

The architecture views already show the structure of the system. 
But it can be hard for users to understand how data is really moving.
LikeC4 let's us define an easy to explore diagram which makes this very clear.

## Step 1: Create `flow.c4`

![Important] Create a new file called `flow.c4`.

This file will hold a dynamic view based on the model you already built.

## Step 2: Add the Initial Request

Start with the smallest possible dynamic view: the user makes a request to the authentication proxy.

```diff
+ views {
+   dynamic view flow {
+     user -> auth.proxy
+   }
+ }
```

This creates the flow diagram, and you can see that inherits the relationship between the elements from the model definitions.

## Step 3: Extend the Flow Through Authentication

Continue the chain through the authentication system. 

```diff
+ // Authentication 
+ auth.proxy -> auth.ldap
+            -> auth.user_db
```

Notice we didn't define the start point of the second link - we don't need to as it is assumed to be the previous object.

Continuting this flow includes links that are not in the model, we have to define the relationships of the return path.

``` diff
+            -> auth.ldap 'Returns results of query'
+            -> auth.proxy 'Approves / Rejects user'
```

Unlike the earlier architecture diagram, the return path matters here because this lesson is about behaviour, not just structure.

## Step 4: Continue the Flow Into `spuc`

Now extend the request into the application itself.

```diff
+
+ // SPUC request
+ auth.proxy -> spuc.SPUCSVi
+            -> spuc.SPUC
```

This shows the request leaving the authentication system and entering the application frontend and backend.

## Step 5: Add Responses and Return Steps

Finish the dynamic view by showing the response path back through the system to the user.

```diff
// SPUC return
+ spuc.SPUC -> spuc.SPUCSVi 'Returns query results'
+           -> spuc.SPUC 'Displays results'
+           -> auth.proxy 'Passes traffic'
+           -> user 'Views results'
```

The exact wording of these labels can be refined later. For now, the key point is that the dynamic view can show a sequence of actions rather than just static relationships.

## Step 6: Add Boundaries for Readability

The flow is now complete, but it can be hard to read without some surrounding context. Add the main system boundaries into the view.

```diff
+     include auth, spuc
```

This makes it easier to see which steps happen inside the authentication system and which happen inside the application.

## Step 7: Review the Result

At this point you should have a dynamic view that shows:

- the user request entering `auth`
- the verification path through `ldap` and `user_db`
- the handoff into `spuc`
- the response path back to the user

Once the flow is visible, try switching the viewer into sequence mode and clicking through the interactions.

This is where the dynamic view becomes much easier to explain to a non-technical audience than a purely structural diagram.

## Next Lesson

Continue to [Deployment diagrams](03-deployment-diagrams.md).
