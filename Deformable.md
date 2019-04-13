# Deformable
## Description
A `Deformable` is used to manage deformation on a `MeshFilter` or `SkinnedMeshRenderer`. It holds a list of deformers which are applied to its mesh.
## Properties
<table>
<th>Name</th>
<th>Description</th>
<th>Type</th>
<tr>
<td>UpdateMode</td>
<td>The method in which the deformable will be updated.</td>
<td>UpdateMode</td>
<tr>
<td>NormalsRecalculation</td>
<td>The method in which normals are recalculated.</td>
<td>NormalsRecalculation</td>
</tr>
<tr>
<td>BoundsRecalculation</td>
<td>The method in which bounds are recalculated</td>
<td>BoundsRecalculation</td>
</tr>
<tr>
<td>ColliderRecalculation</td>
<td>The method in which the assigned calculator is updated.</td>
<td>ColliderRecalculation</td>
</tr>
<tr>
<td>MeshCollider</td>
<td>The collider to sync with the deformable's mesh if ColliderRecalculation is set to Auto.</td>
<td>MeshCollider</td>
</tr>
<tr>
<td>DeformerElements</td>
<td>The list of deformers that may be applied to the mesh.</td>
<td>List<<span>DeformerElement</span>></td>
</tr>
<tr>
<td>CustomBounds</td>
<td>The bounds to use if BoundsRecalculation is set to Custom.</td>
<td>Bounds</td>
</tr>
<tr>
<td>Manager</td>
<td>The manager that will be scheduling the deformable.</td>
<td>DeformableManager</td>
</tr>
<tr>
<td>ModifiedDataFlags</td>
<td>The mesh data that was modified.</td>
<td>DataFlags</td>
</tr>
</table>

## Public Methods
<table>
<th>Name</th>
<th>Description</th>
<tr>
<td>InitializeData</td>
<td>Initializes mesh data.</td>
</tr>
<tr>
<td>PreSchedule</td>
<td>Calls PreProcess on any of its deformers that are going to process mesh data.</td>
</tr>
<tr>
<td>Schedule</td>
<td>Schedules a chain of work to deform the native mesh data.</td>
</tr>
<tr>
<td>ResetMesh</td>
<td>Copies the original vertices, normals, tangents, UVs, colors and bounds onto the deformed mesh.</td>
</tr>
<tr>
<td>ApplyData</td>
<td>Sends the native mesh data to the mesh, updates the mesh collider if required, and then resets the native mesh data.</td>
<tr>
<td>ResetDynamicData</td>
<td>Copies the original native mesh data over the dynamic native mesh data.</td>
</td>
<tr>
<td>RecalculateMeshCollider</td>
<td>Updates the mesh collider, if it exists.</td>
</td>
<tr>
<td>CanUpdate</td>
<td>Returns true if the deformable can update.</td>
</td>
<tr>
<tr>
<td>AddDeformer</td>
<td>Creates and adds a new deformer element.</td>
</td>
<tr>
<tr>
<td>RemoveDeformer</td>
<td>Finds and removes any deformer elements with a matching deformer.</td>
</td>
<tr>
<td>GetMesh</td>
<td>Returns the original mesh.</td>
</td>
<tr>
<td>GetRenderer</td>
<td>Returns the target renderer.</td>
</td>
<tr>
<td>HasTarget</td>
<td>Returns true if the deformables has a target to deform.</td>
</td>
<tr>
<td>ChangeMesh</td>
<td>Initializes mesh data to deform the provided mesh.</td>
</td>
</table>