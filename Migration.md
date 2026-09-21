Breaking changes in major version migrations.

# 3 &rarr; 4


# 2 &rarr; 3
- `DataSize` instances are now immutable, so if you need a different value, make a different instance instead of modifying the existing one.

	<table style="display: table">
		<thead>
			<tr>
				<th>2</th>
				<th>3</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td valign="top" width="9999">
					<pre lang="cs">
	DataSize d = new(1024);
	d.Quantity = 2048;</pre>
				</td>
				<td valign="top" width="9999"><pre lang="cs">
	DataSize d  = new(1024);
	DataSize d2 = new(2048);</pre></td>
			</tr>
		</tbody>
	</table>

- The default unit when constructing a `DataSize` instance without passing any constructor arguments is now bytes instead of bits, to match common usage.

	<table>
		<thead>
			<tr>
				<th>2</th>
				<th>3</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td valign="top" width="9999">
					<pre lang="cs">
	DataSize d = new(1024);
	Debug.Assert(d.Unit, Unit.Bit);</pre>
				</td>
				<td valign="top" width="9999"><pre lang="cs">
	DataSize d = new(1024);
	Debug.Assert(d.Unit, Unit.Byte);</pre></td>
			</tr>
		</tbody>
	</table>
