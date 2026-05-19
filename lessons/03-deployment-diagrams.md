# Deployment Diagrams

## Overview

This lesson adds a deployment view to show where the modelled systems run and how they are arranged in hosting environments.

## Learning Objectives

- Explain what a deployment diagram adds beyond context and container views
- Define deployment nodes in LikeC4
- Model environments and zones
- Create a deployment view that includes deployed instances

## Lesson

This lesson builds directly on the model created in [Main demo](01-main-demo.md).

We have seen how to create architecure and data flow diagrams, but this leaves a gap.
How could someone learn how the elements of a stack were deployed on real infrastucture?

## Step 1: Create `deploy.c4` 

![Important] Create a new file called `deploy.c4`.

This file will hold our deployment diagram.

## Step 2: Add new specification elements

Deployment diagrams use specialised elements, so they don't appear in the main diagrams.

These are called `deploymentNodes` which represent hardware or conceptual boundaries and can container deployed elements of the system being deployed.

We'll create two nodes, environment and zone.

```diff
+ specification {
+  deploymentNode environment
+  deploymentNode zone
+ }
```

## Step 3: Add the deployment model

Next we'll add the model for the deployment, just the scafolding for now.

``` diff
+ deployment {
+  environment deploy {
+
+  }
+ }
```

Here the environment represents the specific deployment and next we will add specific machines.

## Step 4: Add the machines

Now we can add logical machines on which the services will be deployed.

For RSEs a typical deployment might look like:

``` diff
+   zone uomcampus {
+     zone F5 {
+        instanceOf auth
+     }
+      zone RVM {
+       instanceOf spuc
+      }
+    }
```

Where we have defined an outer zone of the university campus, and inner zones
repsenting the institutional load balancer (F5) and specific Research Virtual Machines.

## Step 5: View the diagram

Like the other diagrams we have created, we need to add a view to have the diagram rendered.

```diff
+ views {
+  deployment view deploy {
+    title 'Deployment View'
+    include deploy.**
+  }
+}
```

We give the diagram a title and include not just the deployment and it's children 
`include foo.*` but it's recisive children's children too `foo.**`.

## Step 6: Review the result

All done! You now have a deployment diagram which shows how the application we
have been documenting could be deployed.

## Conclusion

This is the end of the lessons on LikeC4, please give feedback on the issues tab
of this repo if you can and thank you for following along.
