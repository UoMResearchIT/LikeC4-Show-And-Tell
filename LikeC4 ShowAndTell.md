**What is C4?**

C4 is diagram framework which tries to break software up into manageable layers  
Context, container, component, code

Show messy drawio

Look this is horrible  
How does the data flow?  
What is a system? What is a function? 

Show ordered drawio

This still isn't very engaging and it can't be versioned 

**LikeC4 Demo**

Create context.c4  
Define specification

Add person  
Add context, container, component

Docker run  
Show diagram

Define model

Add model user, SPUC, auth,

\+ user \= person 'Sir User'

Click landscape

\+ spuc \= context 'SPUC' 'Space Purple Unicorn Counter'  
\+ auth \= context 'Authentication' 'Our enterprise\\'s authentication layer'

We can see we have boxes on a page \- but how do they connect?

Add user \-\> auth \-\> spuc relationships

\+ user \-\> auth  
\+ auth \-\> spuc

But this isn't very descriptive 

\+ user \-\> auth 'Requests web UI'  
\+ auth \-\> spuc 'Forwards web UI request'  
So… how do we do the layers thing?

We can do this in the same file  
But that can get messy over time   
Let's make another file

Create auth.c4

\+ model {  
\+  extend auth {  
\+    proxy \= container 'Nginx' 'Reverse Proxy'  
\+  }  
\+ }

But hang on… nothing has changed?

The first diagram is a *default* view

From now on we need to add views manually 

\+ views {  
\+  view of auth {  
\+    include \*  
\+  }  
\+ }

A change\! Small one \- now we have the magnifying glass  
Click through

\+ ldap \= container 'LDAP' 'Authentication Provider'  
\+ user\_db \= container 'User Database'

No relationships\! Let's add them

\+ proxy \-\> ldap 'Request user verification'  
\+ ldap \-\> user\_db 'Query user database'

Should we add a return leg?   
I'd argue not \- I'll show you why later   
This is architecture diagram not data flow diagram

Is something missing?   
We can't see the user making the request  
Because we connected it to the top level  
Let's change that to the real component

\- user \-\> auth 'Requests web UI'  
\+ user \-\> auth.proxy 'Requests web UI'  
\-  auth \-\> spuc 'Forwards web UI request'  
\+ auth.proxy \-\> spuc 'Forwards web UI request'

Repeat for the SPUC container

\+ model {  
\+  extend spuc {  
\+    container SPUCSVi 'SPUCSVi' ''The SPUC Super Visualiser'  
\+    container SPUC 'SPUC' 'SPUC Backend'  
\+  
\+    SPUCSVi \-\> SPUC 'API calls'  
\+  }  
\+ }  
\+ views {  
\+  view of spuc {  
\+    include \*  
\+  }  
\+ }  
Modify the link again

\- auth.proxy \-\> spuc 'Forwards web UI request'  
\+ auth.proxy \-\> spuc.SPUCSVi 'Forwards web UI request'

Navigate back to the top  
We now have a C4 diagram\! 

But it's a bit plain… let's add some styling  
Go to context.c4

\- element.person  
\+ element person {  
\+    style {  
\+     shape person  
\+      color red  
\+    }  
\+  }

\- element.container  
\+ element.container { style { color green } }

Go to auth.c4

Let's add an icon

\- proxy \= container 'Nginx'  
\+    proxy \= container {  
 \+     title 'Nginx'  
 \+     description 'Reverse Proxy'  
   \+   icon tech:nginx  
   \+ }

\- user\_db \= container 'User Database'  
\+ user\_db \= container {  
\+     title 'User Database'  
\+      style {  
\+        shape storage  
\+      }  
\+    }

Great\! This should make sense to a dev  
But what if it is more complex? Or you're showing a customer'

Let's show how the data flows

Create flow.c4

\+ views {  
\+  dynamic view flow {  
\+       user \-\> auth.proxy  
\+  }   
\+ }

There we go\! now let's fill in the gaps

\+        \-\> auth.ldap  
\+         \-\> auth.user\_db  
\+         \-\> auth.ldap 'Returns results of query'  
\+         \-\> auth.proxy 'Approves / Rejects user'  
\+         \-\> spuc.SPUCSVi  
\+         \-\> spuc.SPUC  
\+         \-\> spuc.SPUCSVi 'Returns query results'  
\+         \-\> spuc.SPUC 'Displays results'  
\+         \-\> auth.proxy 'Passes traffic'  
\+         \-\> user 'Views results'

Cool but a bit hard to read… let's add in the boundaries to help readability

\+     include auth, spuc

Ready for this?  
Click through it all  
Change to sequence

Finally \- how is this all hosted?  
Can't tell from the diagram  
Let's add a deployment  
Create deploy.c4

First the scafolding  
\+ specification {  
\+  deploymentNode environment  
\+  deploymentNode zone  
\+ }  
\+  
\+ deployment {  
\+  environment deploy {  
\+  
\+  }  
\+ }  
\+  
\+ views {  
\+  deployment view deploy {  
\+    title 'Deployment View'  
\+    include deploy.\*\*  
\+  }  
\+}

Now the machines

\+   zone uomcampus {  
\+     zone F5 {  
\+        instanceOf auth  
\+     }  
\+      zone RVM {  
\+       instanceOf spuc  
\+      }  
\+    }