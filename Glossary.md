# Glossary

Plain explanations of the Blender and FFXIV words used on these pages. You don't need to read this top to bottom.
The other pages link here the first time a word comes up.

## Mesh

A **mesh** is a 3D object made of points (**vertices**) joined by lines (**edges**) into flat faces (usually triangles or
four-sided quads). Clothing, hair, faces and bodies are all meshes.

## Armature and bones

An **armature** is a skeleton made of **bones**. A mesh is attached to an armature, and when the bones move, the mesh
follows. FFXIV bones have names like `j_kosi` (hips) or `j_kao` (head). The game moves your character by moving these
bones.

## Weights

**Weights** say how strongly each bone pulls on each point of a mesh. A point on the knee might follow the thigh bone
at 50 % and the shin bone at 50 %. Together the weights of one point add up to 1.

In Blender, weights are stored as **vertex groups**, one per bone, named after the bone. If a mesh has no weights, it
doesn't move with the character in the game. Giving meshes the right weights is the main job of the
[Weights tab](The-Sidebar#the-tabs).

FFXIV allows each point to follow **at most 8 bones**. Magic Fit's tools keep to that.

## Locked groups

A weight group can be **locked** (the lock icon in Blender's Vertex Groups list). Magic Fit never changes locked groups.
Lock the groups you want to keep before running a tool that replaces weights.

## The Body

**Body** (capital B) is the body mesh your tools measure against. You pick it once, in the **Body** field below the
tabs of the Magic Fit panel, and every tool that works against a body uses it. It is your FFXIV body mesh, with its
armature.

## Rest pose and pose

The **rest pose** is the skeleton's neutral position, with nothing bent or moved. A **pose** is any other position:
an animation frame, bones you moved by hand, or a Customize+ template that scales the bones.

Many Magic Fit tools measure in the rest pose, so their result is the same whether or not the body is posed right
now.

## Shape keys

A **shape key** is a stored alternative shape of a mesh. A slider mixes it in: 0 is the original shape, 1 is the
full alternative. Body mods use shape keys for sizes and styles (a larger chest, for example). Auto Resize
saves its result as a shape key on your clothing.

## Modes

Blender has several **modes**. You change them in the dropdown at the top left of the 3D Viewport.

- **Object Mode:** work on whole objects. Select, move, delete.
- **Edit Mode:** work on a mesh's points, edges and faces.
- **Weight Paint Mode:** paint weights onto a mesh. Red is full weight, blue is none.
- **Pose Mode:** move an armature's bones.

Each Magic Fit tool says which mode it needs. Many buttons switch to the right mode for you.

## Modifiers

A **modifier** changes how an object looks without editing the object itself. Examples are Mirror, Subdivision,
Solidify and Armature (which bends a mesh with its bones). You find them in the wrench tab of the Properties
editor. Some Magic Fit tools can't see through modifiers that change the number of points, and tell you so.

## Loose parts and layers

A **loose part** is a piece of a mesh that isn't connected to the rest: a belt, a buckle, one pant leg. A single
mesh object can hold many loose parts.

**Layers** are parts lying on top of each other, like a lining under a coat or a trim on a panel. Magic Fit keeps
layers together so they move as one.

## Clipping

**Clipping** is when clothing pokes into the body, so you see skin through the cloth or the body through a gap. Magic
Fit can show clipping live as pink marks on the body. See [Body Fit](Body-Fit#clipping-marks).

## UV map

A **UV map** says how a flat texture image wraps around a mesh. Each point of the mesh gets a position on the image.
If the UV map is bad, the texture looks stretched, squashed or overlapping.

## Normals

**Normals** are the direction each point of a mesh faces. They decide how light and shading look. Bad normals show
as dark spots, pinches or hard lines on cloth. **Normal maps** are textures that add fine detail to shading.

## Customize+ template

**Customize+** is a Dalamud plugin for FFXIV that changes the proportions of your character's bones. A **template** is
one such set of changes. Magic Fit can show a template on your model in Blender, so you can check how clothing sits
on a customized character. See [Customize+](Customize-Plus).

## EST entry

New hair needs extra bones to swing. The game decides which hair skeleton a hairstyle loads from its **EST entry**,
a number you set in your mod through Penumbra. Magic Fit's [Hair Weights](Hair-Weights) tells you which number to use.

## Game tools

- **Penumbra:** the mod manager for FFXIV. Mods and their settings live there.
- **TexTools:** a classic modding tool that exports and imports game models and textures.
- **Instant Edit:** a Dalamud plugin that sends models and textures from the game straight into Blender and back. See
  [XIV Instant Edit](https://github.com/link-0402/XIV-Instant-Edit).
- **Yet Another Addon:** a Blender add-on that imports and exports FFXIV models.
- **Dalamud:** the plugin system that XIVLauncher uses to load plugins such as Customize+ and Instant Edit.
