<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Stopwatch - Godot 4</h1>
<h2>Introdução</h2>
<p>O <strong>Stopwatch</strong> é um nó utilitário para medir o tempo decorrido dentro do Godot 4. Ele permite iniciar, pausar, resetar e criar pontos de verificação (checkpoints) do tempo decorrido. Além disso, fornece diferentes formatos de saída para representar o tempo em horas, minutos, segundos e milissegundos.</p>
<h2>Instalação</h2>
<ol>
<li>Adicione a pasta <code inline="">stopwatch</code> dentro do diretório <code inline="">res://addons/</code> do seu projeto.</li>
<li>No editor do Godot, vá até <strong>Project &gt; Project Settings &gt; Plugins</strong>.</li>
<li>Ative o plugin <code inline="">Stopwatch</code>.</li>
</ol>
<h2>Como Usar</h2>
<h3>Adicionando o Stopwatch à Cena</h3>
<ol>
<li>No editor do Godot, adicione um nó do tipo <code inline="">Stopwatch</code> à sua cena.</li>
<li>Configure suas propriedades conforme necessário (exemplo: <code inline="">autostart</code>, <code inline="">process_callback</code>, etc.).</li>
<li>Utilize os métodos e sinais disponíveis para controlar e obter informações sobre o tempo decorrido.</li>
</ol>
<h2>Propriedades</h2>

Propriedade | Tipo | Descrição
-- | -- | --
process_callback | String | Define se o tempo será atualizado no _process ou _physics_process (Idle ou Physics).
autostart | bool | Define se o cronômetro inicia automaticamente ao entrar na árvore de cena.
pause_on_reset | bool | Define se o cronômetro pausa ao ser resetado.
elapsed_time | float | Tempo decorrido desde o início do cronômetro.
paused | bool | Define se o cronômetro está pausado ou não.
checkpoints | Array | Lista de pontos de verificação com tempos registrados.


<h2>Métodos Auxiliares</h2>
<h3>Converter Tempo para Dicionário</h3>
<pre><code class="gdscript">var time_dict = stopwatch.get_elapsed_time_as_dictionary()
print("Horas:", time_dict["hours"], "Minutos:", time_dict["minutes"], "Segundos:", time_dict["seconds"], "Milissegundos:", time_dict["milliseconds"])
</code></pre>
<h3>Formatar Tempo Estático</h3>
<pre><code class="language-gdscript">var formatted_time = Stopwatch.get_time_as_formatted_string(1234.567, "{hh}:{MM}:{ss}:{mmm}")
print("Tempo formatado:", formatted_time)
</code></pre>
<h2>Conclusão</h2>
<p>O <strong>Stopwatch</strong> é um poderoso utilitário para medir o tempo dentro do Godot 4, permitindo fácil manipulação e formatação do tempo decorrido. Ele pode ser útil para diversas funcionalidades, como timers, medições de desempenho e mecânicas baseadas em tempo.</p></body></html><!--EndFragment-->
</body>
</html>


