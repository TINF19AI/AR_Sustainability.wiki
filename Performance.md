# Performance Optimizations

As the AR application has to render 40.000 cups, some performance optimizations have to be made.

## Occlusion Culling

Occlusion culling by Unity is not possible as our objects are dynamically
placed. The reasoning behind is that the culling has to be *baked* before
runtime.

We have implemented our occlusion culling manually by deactivating the cup
GameObjects that are in the middle of the box. As they can't be seen from the
outside, they can be hidden by setting `SetActive(false)`. An example can be
seen in this image:

[[assets/hide_cups.png]]

[Unity Documentation: Occlusion culling](https://docs.unity3d.com/Manual/OcclusionCulling.html)

## GPU Instancing

[Unity Documentation: GPU Instancing](https://docs.unity3d.com/Manual/GPUInstancing.html)