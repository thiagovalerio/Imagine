# Guia: materiais MovieTV (cartazes e trailers)

Para: Rafaela / Analu
Enquanto o Thiago está de férias

---

## O que a automação faz

Você passa o nome do filme e a automação:

1. procura o filme na **Claquete**;
2. baixa o **cartaz** e o link do **trailer**;
3. converte o cartaz em três tamanhos (`gd.jpg`, `md.jpg`, `pq.jpg`) e o trailer em vídeo com o logo da Moviecom;
4. junta tudo numa pasta por filme, dentro de uma pasta com a data do dia.

Leva de 3 a 10 minutos por lote.

---

## Caminho 1: pedir ao Claude (recomendado)

1. No **computador da Tripé** (o mesmo que o Thiago usa), abra o **app do Claude**, na aba **Code**.
2. Abra uma conversa nova na pasta de trabalho de sempre.
3. Escreva o pedido assim:

   ```
   preciso desses materiais:

   * Psicopata Vitoriana
   * Noite Ainda Mais Infeliz
   ```

4. O Claude responde com uma tabela dos filmes encontrados e avisa que a automação está rodando. **Deixe a conversa e o computador ligados.**
5. Quando termina, ele manda outra tabela com os arquivos de cada filme e os links dos trailers.

### Se o Claude disser que não achou o filme

Às vezes a Claquete abrevia o título ou existem dois filmes parecidos.

1. Abra o site da Claquete e procure o filme.
2. Copie o link da página do filme.
3. Mande o link para o Claude: `use este link: https://...`

---

## Onde ficam os arquivos

Pasta do job: `/mnt/ssd2t/JOBS/MovieTv`

| O que | Onde |
|---|---|
| Materiais prontos (cartaz + trailer) | `Cartazes/Saída/AAAA-MM-DD/<Nome do filme>/` |
| Trailers convertidos (cópia) | `Trailer/Saída/` |
| Avisos sobre o logo cobrindo algo no trailer | `Trailer/Saída/_avisos/` |
| Motivo de erros | `.log` na pasta `Erro/` |

Cada pasta de filme deve ter: `gd.jpg`, `md.jpg`, `pq.jpg` e `<Nome> trailer.mp4`.
Trailers com menos de 1 minuto também ganham uma versão **videowall**.

---

## Caminho 2: manual (se o Claude não estiver disponível)

A automação vigia as pastas sozinha. Basta colocar os arquivos lá:

1. **Cartaz:** salve a imagem do cartaz (JPG) em `Cartazes/`, com o nome do filme.
   Ex.: `Cartazes/Psicopata Vitoriana.jpg`
   Na Claquete, o cartaz grande fica no endereço `fotos/filmes/poster/<id>_grande.jpg`.
2. **Trailer:** crie ou edite um `.txt` em `Trailer/` com uma linha por filme:
   ```
   Psicopata Vitoriana | https://www.youtube.com/watch?v=Sfcx1PaREBM
   ```
3. Espere de 3 a 10 minutos e confira:
   - cartaz em `Cartazes/Saída/<Nome>/`
   - trailer em `Trailer/Saída/<Nome> trailer.mp4`
4. Copie o trailer para a pasta do cartaz e mova a pasta para `Cartazes/Saída/<data de hoje>/`.

**Regras do nome:** use exatamente o mesmo nome no `.jpg` e no `.txt`. Troque `:` por ` -`
(ex.: `Duna: Parte 3` vira `Duna - Parte 3`).

---

## Checklist antes de enviar ao cliente

- [ ] A pasta tem `gd`, `md`, `pq` e o trailer.
- [ ] O cartaz é do filme certo (confira o título e a arte).
- [ ] Se houver aviso em `_avisos/`, abra a imagem e veja se o logo está cobrindo texto ou marca do trailer.

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| Trailer não baixa, filme de terror ou adulto | Restrição de idade no YouTube. Procure outro link do trailer (canal oficial da distribuidora) ou baixe o vídeo manualmente. |
| Erro "Please sign in" no `.log` | Os cookies do YouTube venceram. É preciso renovar o arquivo `/opt/movietv/cookies.txt`; as instruções estão no `LEIA-ME.txt` em `_automacao/`. Se não conseguirem, chamem o suporte. |
| Baixou o filme errado | Apague o `.jpg` em `Cartazes/` e a linha no `.txt` antes da conversão, ou apague depois a pasta em `Cartazes/Saída`. Peça de novo usando o link da Claquete. |
| Nada aparece depois de 15 min | Confira se o computador está ligado e veja a pasta `Erro/`. |

---

## Mais detalhes

`/mnt/ssd2t/JOBS/MovieTv/_automacao/LEIA-ME.txt`
