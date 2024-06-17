# Evaluation Proposal
Implement mesh (3D) and sprite (2D) generators in Unity and Godot game engines and compare the performance of identical scenes with / without different methods of optimising the number of draw calls implemented in these game engines.


# Intro
Unity and Godot are two prominent game development engines, each with its own strengths. Unity is well-known for its robust feature set and extensive platform support, while Godot is celebrated for its lightweight, flexible design and open-source nature. Both engines offer advanced rendering capabilities, such as Unity's Entity Component System (ECS) and Godot's MultiMesh, which are designed to optimise performance in complex scenes.

_“The Entities package, part of Unity's Data-Oriented Technology Stack (DOTS), provides a data-oriented implementation of the Entity Component System (ECS) architecture.”_ [from [docs.unity.com](https://docs.unity3d.com/Packages/com.unity.entities@1.2/manual/index.html)]

_“MultiMesh provides low-level mesh instancing. Drawing thousands of MeshInstance3D nodes can be slow, since each object is submitted to the GPU then drawn individually. MultiMesh is much faster as it can draw thousands of instances with a single draw call, resulting in less API overhead. As a drawback, if the instances are too far away from each other, performance may be reduced as every single instance will always render (they are spatially indexed as one, for the whole object). Since instances may have any behaviour, the AABB used for visibility must be provided by the user.”_ [from [ docs.godotengine.org](https://docs.godotengine.org/en/stable/classes/class_multimesh.html#description)]

The aim of this evaluation is to compare the performance of Unity and Godot in both 2D and 3D rendering. The comparison will include traditional rendering techniques and advanced methodologies such as Entity Component System (ECS) in Unity and MultiMesh in Godot. This analysis seeks to determine which engine performs better under various rendering scenarios.

# Implementation
Two sets of game prototypes (one in 2D and one in 3D) were created in both Unity and Godot, with further implementation of ECS in Unity and MultiMesh in Godot for the advanced rendering scenarios.

The following development environment was used for prototyping:
* Unity Version: 2022.3.21 LTS (URP)
* Godot Version: 4.2
* CPU: Intel Core i7-8559U 2.7GHz
* GPU: Intel Iris Plus Graphics 655
* RAM: 16GB DDR4
* OS: Windows 10 Pro

The prototypes used an identical set of assets: 2D sprites and 3D meshes, with identical behaviour for game objects.
Each prototype represents a game scene with object spawners for rendering and logic for controlling them. Below are the code snippets implementing each of them:
For the **regular generation** of 2D sprites and 3D meshes in Unity, both with and without behaviour, _PrefabSpawner.cs_ is used. This script handles the instantiation of objects in circular patterns with renderers.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/d2233b59-3dd3-40a7-83e5-0556a8230b53" width="750">

Additionally, to display the current FPS value (without vertical synchronisation), a pair of classes is used: _HudController.cs_ and _HudView.cs_, along with an auxiliary class for switching between scenes with different implementations: _SceneHandler.cs_.
The object behaviour is implemented using the classes _RotationBehaviour2D.cs_ and _RotationBehaviour3D.cs_.
The objects with renderers are prefabs named _SimpleHumster - [name of technique]_ and _SimpleFish - [name of technique]_.

To use the ECS pattern and technology in Unity, we first need to create a sub-scene.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/7e2d71a7-cd3d-4784-a7a1-4eb048fe2d8c" width="270">


Next, we create code for the component, entity, and its baker, as well as the system used in ECS (_Spawner.cs_, _SpawnerAuthoring.cs_, and _SpawnerSystem.cs_).


<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/f8848108-cb0e-427f-89f9-1c36085a3ae9" width="300"> 
<br/><br/> 
<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/b04e5d54-f226-4918-b807-32b653a8ee2d" width="600">
<br/><br/>   
<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/5326958d-14d1-4ddf-8d6e-e58501eb6795" width="900">

We also create corresponding components, entities, and systems for the rotation behaviour of the object.

For the prototype in Godot, I will also implement a similar structure for the project and scene. A fragment is shown below, except that all 2D spawners are located in one scene, _Performance2D.tscn_, and all 3D spawners in _Performance3D.tscn_.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/f9145cf5-dda4-433d-b001-4d7e96b32e3a" width="200"> <img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/47db20fd-095f-497e-b6e5-f9e66dda5ae2" width="200"> 

The prototype implementation is also similar to Unity, presented in the _PrefabSpawner.gd_, _Behaviour*.cs_ scripts.:

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/5c2f947f-5a87-4cb7-80d4-64c641f1b77c" width="600">
<br/><br/>   
<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/47a42cab-07e1-4795-8962-69b9365ea339" width="560"> 
<br/><br/> 

The implementation of the rendering optimization technology MultiMesh is presented in the corresponding scripts for 2D and 3D respectively.
  
<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/b9c9f35f-3341-452b-89b4-0eb0553ae6cc" width="690"> 
<br/><br/>   
<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/6999358a-ba57-4bc9-ae46-387b410a3733" width="550"> 

# Results and analysis

Let's consider the obtained results of FPS measurements of scene rendering depending on the number of objects.

First, let's consider 2D rendering in Unity. It is clear that rendering objects without behaviour is faster than other methods, so we will not consider it further and focus on regular instancing and the use of ECS. Here, we can notice a performance gain of 25 to 55% relative to the regular rendering method.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/a9c936a3-fd6e-45d8-9638-9630b211d6c8" width="500">

A similar picture is observed for 3D in Unity.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/18143d6c-531d-448e-adf1-17193c03ecc9" width="500">

In Godot, we can notice approximately the same ratios for using regular rendering and when using the MultiMesh technology. In this case, the result is even more evident.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/270c3531-b31b-4206-a1e1-487e6776c0ea" width="500">


<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/d69d3c6d-ed30-42b5-bd8f-ecde1069134e" width="500">

As for the comparison between Godot and Unity, for 2D MultiMesh, Godot wins in performance over Unity ECS, which can be explained by the separate 2D renderer in Godot.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/25eb35bc-9676-4636-aaad-09e4f0564503" width="500">

In the case of a 3D scene, Unity ECS shows better performance compared to MultiMesh in Godot.

<img src="https://github.com/EmperorGlitch/advanced-tools-prototype/assets/66968681/18ebf337-fbc6-47a1-a3b7-e108b6aabf79" width="500">


# Conclusion

Both Unity and Godot offer strong performance in 2D and 3D rendering, with specific strengths.

Godot tends to perform better in rendering 2D graphics, thanks to its specialized 2D rendering system and MultiMesh technology, which often result in higher performance and optimization. This makes Godot a strong contender for developing 2D games, offering excellent capabilities and speed. On the other hand, Unity generally shows better results in 3D rendering, particularly with the use of ECS (Entity Component System), which can more efficiently manage large volumes of data and objects.

**Unity:** Recommended for high-complexity projects requiring advanced rendering and extensive feature support.

**Godot:** Ideal for projects where development speed and efficient resource usage are priorities, and for platforms with stricter constraints on build sizes.

Choosing between Unity and Godot should be based on specific project needs, considering performance, development time, and target platform requirements.

