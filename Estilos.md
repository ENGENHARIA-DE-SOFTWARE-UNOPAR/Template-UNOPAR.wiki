Para utilizar o posicionamento de referencias no texto como por exemplo:

```latex
\begin{table}[H]
\center
  \caption{Criação do banco de dados}
  \begin{tabular}{ | c | c  | c | c |}
      \hline
      \textbf{Nome} & \textbf{Cliente VIP} & EMAIL & TELEFONE \\
          & (1-SIM / 0-Não)  &  &    \\
      \hline
          João & 1 & joao@email.com & 9999-1111, 8888-1111 \\
      \hline
          Marcos & 0 &  & 9999-2222 \\
      \hline
          Maria & 1 &maria@email.com & 9999-3333, 8888-3333, 9988-3000 \\
      \hline
  \end{tabular}
  \label{tab:banco}
  \flushleft % Alinha a esquerda a referencia
  %\raggedleft

  {\fontsize{10pt}{\baselineskip}\selectfont
    Fonte: \citeonline{aula:2024}}
\end{table}
```

* Observe o uso do ```\flushleft```, neste caso é o alinhamento a esquerda dentro de ambientes.
### Alinhamento em ambientes
<table><thead><tr><th>alinhamento</th><th>ambiente</th></tr></thead><tbody>
<tr><td>à esquerda</td><td><code class="hljs">flushleft</code></td></tr>
<tr><td>à direita</td><td><code class="hljs">flushright</code></td></tr>
<tr><td>centralizado</td><td><code class="hljs">center</code></td></tr>
</tbody></table>

### Alinhamento em texto

<table><thead><tr><th>alinhamento</th><th>comandos</th></tr></thead><tbody>
<tr><td>à esquerda</td><td><code class="hljs">\raggedleft</code></td></tr>
<tr><td>à direita</td><td><code class="hljs">\raggedright</code></td></tr>
<tr><td>centralizado</td><td><code class="hljs">\centering</code></td></tr>
</tbody></table>