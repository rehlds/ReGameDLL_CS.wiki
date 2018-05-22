<table>
	<tr>
		<td>
			<h4 align="center" style="font-weight: 600;">Trigger_setorigin</h4>
			<img src="https://user-images.githubusercontent.com/5860435/40359406-db68afd2-5dec-11e8-9342-5bd99c1f9d9d.jpg" />
		<p align="center">Point entity</p><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
		</td>
		<td>
			<h3>Description</h3>
			<ul>Copies the position and orientation of one entity to another, providing several additional options for angles and relative rotation. Entities moved with this won't shove away any objects blocking them, but pass through them, blocking said objects instead. (This entity does set the origin, it does not perform movement of an entity) This entity has several inconsistencies in its design.</ul>
			<h3>Properties</h3>
				<ul>
					<blockquote>
						Target - <i>(target) (String)</i>
						<ul>When an entity is activated, it triggers the entity with the name specified by Target.</ul>
						<hr>
						Copy Pointer - <i>(copypointer) (String)</i>
						<ul>The entity to copy coordinates/angles from.</ul>
						<hr>
						Position Offset (X, Y, Z) - <i>(offset) (String)</i>
						<ul>Offset the target entity by this vector when "Offset Difference" is set.</ul>
						<hr>
						Angle Offset (X, Y, Z) - <i>(angleoffset) (String)</i>
						<ul>Offsets the target entity's angles by this value when trigger_setorigin is first activated. Will only touch angles set to be copied 
as per spawnflags.</ul>
						<hr>
						Invert X Angle - <i>(invert_x) (Choices)</i>
						<ul>Use inverted pitch for the target entity's orientation.</ul>
						<hr>
						Invert Y Angle - <i>(invert_y) (Choices)</i>
						<ul>Use inverted yaw for the target entity's orientation.</ul>
						<hr>
						Invert Z Angle - <i>(invert_z) (Choices)</i>
						<ul>Use inverted roll for the target entity's orientation.</ul>
					</blockquote>
				</ul>
				<h3>Flags</h3>
				<ul>
					<li>1: "Constant": Always update the target's position and orientation.</li>
					<li>4: "Set Once": Only update the target once and remove the trigger_setorigin from the game afterwards.</li>
					<li>8: "Lock Offsets": Use the vector between the target and the copypointer plus the "Offset"-keyvalue as the offset vector.</li>
					<li>16: "Copy X Angle": Copy the X angle of the copypointer.</li>
					<li>32: "Copy Y Angle": Copy the Y angle of the copypointer.</li>
					<li>64: "Copy Z Angle": Copy the Z angle of the copypointer.</li>
					<li>128: "Copy X Axis": Copy the X axis of the copypointer.</li>
					<li>256: "Copy Y Axis": Copy the Y axis of the copypointer.</li>
					<li>512: "Copy Z Axis": Copy the Z axis of the copypointer.</li>
					<li>1024: "Skip Initial Set": If set, the target entity will not be moved to the copypointer's origin before doing the offset difference calculation (set this unless you want the target entity stuck to the center of the copypointer).</li>
				</ul>
		</td>
	</tr>
</table>