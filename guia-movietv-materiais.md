# Guia: materiais MovieTV (cartazes e trailers)

Para: Rafaela / Analu
Enquanto o Thiago está de férias

---

## Como funciona

A automação vigia duas pastas e converte sozinha tudo o que é colocado nelas:

- um **cartaz** (`.jpg`) colocado em `Cartazes/` vira `gd.jpg`, `md.jpg` e `pq.jpg`;
- um **link de trailer** colocado num `.txt` em `Trailer/` vira um vídeo `.mp4` com o logo da Moviecom.

Vocês só precisam **colocar os arquivos**, **esperar** e **organizar a pasta final**.

Pasta do job: `/mnt/ssd2t/JOBS/MovieTv`

---

## Passo 1: achar o filme na Claquete

1. Abra o site da **Claquete** e procure o filme pelo nome (ou pelo calendário de estreias do mês).
2. Confira se é **o filme certo**. A Claquete às vezes abrevia o título, e pode haver filmes com nomes parecidos (ex.: "O Nascimento" × "O Nascimento de Cristo: Zero D.C.").
3. Deixe a página do filme aberta.

## Passo 2: baixar o cartaz

1. Na página do filme, clique com o botão direito no cartaz e escolha **"Abrir imagem em nova aba"**.
2. O endereço termina em `_grande.jpg` (ex.: `.../fotos/filmes/poster/17471_grande.jpg`). Se terminar diferente, troque o final para `_grande.jpg`, que é a versão em tamanho grande (500×735).
3. Salve a imagem **com o nome do filme** dentro de `Cartazes/`.
   Ex.: `/mnt/ssd2t/JOBS/MovieTv/Cartazes/Psicopata Vitoriana.jpg`

## Passo 3: pegar o link do trailer

1. Na página do filme, dê play no trailer e abra o vídeo no YouTube (clique no logo do YouTube no player).
2. Copie o endereço do vídeo, no formato `https://www.youtube.com/watch?v=...`.
   Se a Claquete não tiver trailer, procure no YouTube, de preferência no canal oficial da distribuidora.

## Passo 4: mandar o trailer para a automação

1. Em `Trailer/`, crie um arquivo de texto (ex.: `pedidos.txt`) ou abra o que já existir.
2. Escreva **uma linha por filme**, com o nome, uma barra vertical e o link:
   ```
   Psicopata Vitoriana | https://www.youtube.com/watch?v=Sfcx1PaREBM
   Noite Ainda Mais Infeliz | https://www.youtube.com/watch?v=JysxgGOqUgw
   ```
3. Salve o arquivo.

**Regras do nome (importante):**
- Use **exatamente o mesmo nome** no `.jpg` e no `.txt`, com as mesmas maiúsculas, acentos e espaços.
- Troque `:` por ` -` (ex.: `Duna: Parte 3` vira `Duna - Parte 3`).

## Passo 5: esperar a conversão (3 a 10 minutos)

Confira se apareceram:

- `Cartazes/Saída/<Nome do filme>/` com `gd.jpg`, `md.jpg` e `pq.jpg`;
- `Trailer/Saída/<Nome do filme> trailer.mp4`;
- se o trailer tiver menos de 1 minuto, também uma versão **videowall** em `Trailer/Saída/`.

Se depois de 15 minutos nada aparecer, veja a pasta `Erro/` (ver "Problemas comuns").

## Passo 6: organizar a pasta final

1. **Copie** (não mova) o `<Nome> trailer.mp4`, e o videowall se houver, de `Trailer/Saída/` para `Cartazes/Saída/<Nome do filme>/`.
2. Em `Cartazes/Saída/`, crie uma pasta com a data de hoje no formato `AAAA-MM-DD` (ex.: `2026-12-15`), se ela ainda não existir.
3. **Mova** a pasta do filme para dentro da pasta da data.

Resultado final:

```
Cartazes/Saída/2026-12-15/
└── Psicopata Vitoriana/
    ├── gd.jpg
    ├── md.jpg
    ├── pq.jpg
    └── Psicopata Vitoriana trailer.mp4
```

## Passo 7: conferir antes de enviar

- [ ] A pasta tem `gd`, `md`, `pq` e o trailer.
- [ ] O cartaz é do filme certo (confira o título e a arte).
- [ ] O trailer é do filme certo (assista ao começo).
- [ ] Veja se há aviso em `Trailer/Saída/_avisos/` com o nome do filme. Se houver, abra a imagem e verifique se o logo da Moviecom está cobrindo algum texto ou marca do trailer.

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| O trailer não baixa (comum em filmes de terror ou adultos) | O vídeo tem restrição de idade no YouTube. Tente outro link do mesmo trailer (outro canal oficial). Se nenhum funcionar, baixe o trailer de outra fonte e avise o Thiago na volta. |
| Erro "Please sign in" no `.log` da pasta `Erro/` | O acesso da automação ao YouTube venceu. A solução está no `LEIA-ME.txt` (veja abaixo). Se não conseguirem, guardem os pedidos e chamem o suporte. Os cartazes continuam funcionando normalmente. |
| Converteu o filme errado | Apague a pasta errada em `Cartazes/Saída/` e o trailer errado em `Trailer/Saída/`. Refaça os passos 2 a 4 com o filme certo. |
| Colocou o filme errado e percebeu antes da conversão | Apague o `.jpg` de `Cartazes/` e a linha do `.txt`. |
| O cartaz saiu, mas o trailer não (ou o contrário) | Confira se o nome está **idêntico** no `.jpg` e no `.txt`. |
| Nada aparece depois de 15 min | Confira se o computador da Tripé está ligado e veja a pasta `Erro/`. |

---

## Mais detalhes

`/mnt/ssd2t/JOBS/MovieTv/_automacao/LEIA-ME.txt`
