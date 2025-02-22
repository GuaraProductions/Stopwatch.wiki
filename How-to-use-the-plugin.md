<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Stopwatch Plugin - Godot 4</h1>
<h2>Introduction</h2>
<p>The <strong>Stopwatch</strong> is a utility node for measuring elapsed time within Godot 4. It allows you to start, pause, reset, and create checkpoints for elapsed time. Additionally, it provides different output formats to represent time in hours, minutes, seconds, and milliseconds.</p>
<h2>Installation</h2>
<ol>
<li>Add the <code inline="">stopwatch</code> folder inside the <code inline="">res://addons/</code> directory of your project.</li>
<li>In the Godot editor, go to <strong>Project &gt; Project Settings &gt; Plugins</strong>.</li>
<li>Enable the <code inline="">Stopwatch</code> plugin.</li>
</ol>
<h2>How to Use</h2>
<h3>Adding the Stopwatch to the Scene</h3>
<ol>
<li>In the Godot editor, add a <code inline="">Stopwatch</code> node to your scene.</li>
<li>Configure its properties as needed (e.g., <code inline="">autostart</code>, <code inline="">process_callback</code>, etc.).</li>
<li>Use the available methods and signals to control and retrieve information about elapsed time.</li>
</ol>
<h2>Properties</h2>

Property | Type | Description
-- | -- | --
process_callback | String | Defines whether time updates in _process or _physics_process (Idle or Physics).
autostart | bool | Determines whether the stopwatch starts automatically when it enters the scene tree.
pause_on_reset | bool | Determines whether the stopwatch pauses when reset.
elapsed_time | float | Time elapsed since the stopwatch started.
paused | bool | Indicates whether the stopwatch is paused.
checkpoints | Array | A list of recorded checkpoint times.


<h2>Auxiliary Methods</h2>
<h3>Convert Time to Dictionary</h3>
<pre><code class="language-gdscript">var time_dict = stopwatch.get_elapsed_time_as_dictionary()
print("Hours:", time_dict["hours"], "Minutes:", time_dict["minutes"], "Seconds:", time_dict["seconds"], "Milliseconds:", time_dict["milliseconds"])
</code></pre>
<h3>Format Static Time</h3>
<pre><code class="language-gdscript">var formatted_time = Stopwatch.get_time_as_formatted_string(1234.567, "{hh}:{MM}:{ss}:{mmm}")
print("Formatted time:", formatted_time)
</code></pre>
<h2>Conclusion</h2>
<p>The <strong>Stopwatch</strong> is a powerful utility for measuring time in Godot 4, allowing easy manipulation and formatting of elapsed time. It can be useful for various functionalities such as timers, performance measurements, and time-based mechanics.</p></body></html><!--EndFragment-->
</body>
</html>