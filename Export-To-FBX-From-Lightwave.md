## Prerequisites
1. Unity does not support concave mesh collider combined with rigidbody. If that is needed the model must be split into convex submeshes. The submesh does not need to be closed but it must have some kind of volume. Flat submeshes wont work.

## Process
1. Add the object to a scene in Layout.
2. Open the Export to FBX dialog
3. Uncheck Embedded Textures
4. Export
