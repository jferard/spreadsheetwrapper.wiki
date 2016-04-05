# Implementation details
Here are some specifics concerning the libraries used:

||jOpenDocument|odfdom|simpleodf|simpleods|jxl|poi|
|---|---|---|---|---|---|---|
|document is initialized*|no|yes|no|yes|yes|yes|
|document is writable|yes|yes|yes|can't read documents|writer!=reader|yes|
|saveAs|yes|yes|yes|no|no|no|yes|

*if no, there is a dummy sheet that is created with the new document