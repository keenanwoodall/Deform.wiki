# Deformer
## Description
A `Deformable` is used to manage deformation on a `MeshFilter` or `SkinnedMeshRenderer`. It holds a list of deformers which are applied to its mesh.
## Constant Properties
<table>
<tr>
<td>COMPILE_SYNCHRONOUSLY</td>
<td>Every job used by a deformer that is compiled by Burst sets the attribute's "CompileSynchronously" property to this boolean. Change this if you want to change how all deformer jobs are compiled.</td>
</tr>
<tr>
<td>DEFAULT_BATCH_COUNT</td>
<td>The default batch count you can use for deformer's jobs. It's really just here for people who don't know what the batch count means.</td>
</tr>
</table>

## Properties
<table>
<tr>
<td>update</td>
<td>When false the deformer will be ignored by Deformables.</td>
</tr>
<tr>
<td>RequiresUpdatedBounds</td>
<td>Notifies the deformable that the deformer would like the mesh data to have updated bounds (bounds are not normally updated between deformers)</td>
</tr>
<tr>
<td>DataFlags</td>
<td>Defines the type of mesh data the deformer will be changing.</td>
</tr>
</table>

## Public Methods
<table>
<tr>
<td>PreProcess</td>
<td>Called before Process. Often used to initialize data.</td>
</tr>
<tr>
<td>Process</td>
<td>Schedules a job to process the data which should depend on "dependency" and returns its handle.</td>
</tr>
<tr>
<td>CanProcess</td>
<td>Returns true if "update" and "isActiveAndEnabled" is true.</td>
</tr>
</table>