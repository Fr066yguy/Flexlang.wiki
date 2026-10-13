<html>
<body>
<!--StartFragment--><html><head></head><body><h1>FlexLang Syntax Guide</h1><p>Welcome to the FlexLang Syntax Guide!</p><p>This page explains the basic structure of FlexLang programs, including strings, variables, operators, comments, lists, conditions, and code blocks.</p><p>FlexLang is a Python-powered, plugin-based language. The exact syntax available to a program depends on the features loaded by its plugins.</p><hr><h2>1. Basic Program Structure</h2><p>FlexLang programs use the <code inline="">.flx</code> file extension.</p><p>Example:</p><pre><code class="language-flexlang">create player set "Alex"
create score set 10

say "Welcome, {player}!"
say "Your score is {score}"
</code></pre><p>Each instruction is written on its own line.</p><p>Save this code as <code inline="">hello.flx</code>, then run it from the project directory:</p><pre><code class="language-powershell">flxrun hello.flx
</code></pre><p>Alternatively, if you haven't configured <code inline="">flxrun</code>, use:</p><pre><code class="language-powershell">py engine.py hello.flx
</code></pre><hr><h2>2. Strings and Text</h2><p>Strings represent text and are commonly written inside quotation marks.</p><pre><code class="language-flexlang">create name set "Alex"
say "Hello, world!"
say "Welcome, {name}!"
</code></pre><p>FlexLang supports variable interpolation in strings through the syntax shown above, provided the relevant feature is loaded.</p><p>Use quotation marks around text values.</p><hr><h2>3. Variables</h2><p>Variables store values that can be reused throughout a program.</p><p>Create a variable:</p><pre><code class="language-flexlang">create score set 100
create player set "Alex"
create active set true
</code></pre><p>Update a variable:</p><pre><code class="language-flexlang">score = score + 25
</code></pre><p>Display a variable:</p><pre><code class="language-flexlang">say "Score: {score}"
</code></pre><p>See the <strong>Variables</strong> wiki page for more details.</p><hr><h2>4. Numbers and Operators</h2><p>FlexLang's math feature supports arithmetic operations.</p>
Operator | Meaning | Example
-- | -- | --
+ | Addition | score = score + 5
- | Subtraction | score = score - 2
* | Multiplication | score = score * 3
/ | Division | score = score / 2

<p>Examples:</p><pre><code class="language-flexlang">score == 100
score != 0
score &gt; 50
score &lt; 200
score &gt;= 100
score &lt;= 100
</code></pre><p>The exact way comparison results are used depends on the comparison and condition plugins.</p><hr><h2>7. Conditions</h2><p>Conditions allow programs to make decisions.</p><p>FlexLang includes an <code inline="">if/else</code> feature. A typical block-style example is:</p><pre><code class="language-flexlang">if score &gt;= 100
    say "Level complete!"
else
    say "Keep going!"
end
</code></pre><p>Check that your installed <code inline="">if_else.py</code> plugin supports this exact block syntax before relying on it.</p><p>See the <strong>Conditions</strong> wiki page for a dedicated guide.</p><hr><h2>8. Lists</h2><p>Lists store multiple values under one variable name.</p><p>Create a list:</p><pre><code class="language-flexlang">list.create inventory
</code></pre><p>Add items:</p><pre><code class="language-flexlang">list.add inventory "Iron"
list.add inventory "Copper"
</code></pre><p>Display the list:</p><pre><code class="language-flexlang">list.show inventory
</code></pre><p>Lists are provided by the lists plugin.</p><p>See the <strong>Lists</strong> wiki page for more commands.</p><hr><h2>9. Importing Other Files</h2><p>The import feature lets you reuse code from other <code inline="">.flx</code> files.</p><p>For example:</p><pre><code class="language-flexlang">import "helper.flx"
</code></pre><p>This imports code from <code inline="">helper.flx</code>, subject to the restrictions implemented by your import plugin.</p><p>Imported files should be kept in the permitted project directory.</p><p>See the <strong>Imports</strong> wiki page for more information.</p><hr><h2>10. Try and Catch</h2><p>The error-handling plugin provides <code inline="">try</code> and <code inline="">catch</code> blocks.</p><p>Example:</p><pre><code class="language-flexlang">try
    say "Running protected code"
catch error
    say "An error occurred: {error}"
end
</code></pre><p>This example illustrates the intended structure. Error handling depends on the behavior of your installed plugin and the way the engine reports errors.</p><hr><h2>11. Input and Other Features</h2><p>Additional plugins can add syntax for input, delays, random values, games, terminal operations, and more.</p><p>The available commands depend on the plugins included with your copy of FlexLang.</p><p>Check the <code inline="">features/</code> folder to discover the capabilities available in your installation.</p><hr><h2>12. Common Syntax Mistakes</h2><h3>Missing quotation marks</h3><p>Incorrect:</p><pre><code class="language-flexlang">create name set Alex
</code></pre><p>Correct:</p><pre><code class="language-flexlang">create name set "Alex"
</code></pre><h3>Using a missing plugin</h3><p>If FlexLang doesn't recognize an instruction, check whether the plugin implementing it exists and loads successfully.</p><h3>Incorrect file extension</h3><p>Save FlexLang programs as <code inline="">.flx</code> files rather than <code inline="">.txt</code> files.</p><h3>Missing block endings</h3><p>If a feature uses <code inline="">end</code> to close a block, make sure the block is properly terminated.</p><hr><h2>What's Next?</h2><p>Continue learning FlexLang:</p><ul><li><p><strong>Getting Started</strong> — install and run FlexLang.</p></li><li><p><strong>Variables</strong> — create and update values.</p></li><li><p><strong>Math</strong> — calculate results.</p></li><li><p><strong>Lists</strong> — store collections.</p></li><li><p><strong>Conditions</strong> — control program flow.</p></li><li><p><strong>Imports</strong> — reuse other files.</p></li><li><p><strong>Plugin Development</strong> — create custom features.</p></li></ul><p><strong>Project repository:</strong> <a href="https://github.com/Fr066yguy/Flexlang">https://github.com/Fr066yguy/Flexlang</a></p><p><em>FlexLang — Built with Python. Extended with plugins. Made to evolve.</em></p></body></html><!--EndFragment-->
</body>
</html>