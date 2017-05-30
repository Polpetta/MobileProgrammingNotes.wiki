# Collaborare

Il template presenta un metodo semplice e automatico per la compilazione. Per funzionare correttamente però è necessario avere installato i seguenti gli strumenti:
- Linux
- Make
- Latexmk
- Latex

## Aggiungere materiale

Per aggiungere materiale è necessario eseguire i seguenti passi:

- muoversi nella cartella `res/sections`
- creare un nuovo file, che deve mantenere la seguente sintatti: `<numero> - <nomefile>.tex`
Dove:
  - il `numero` rappresenta l'ordine in cui verrà incluso il file nel documento. Quindi ad esempio se ho `1 - A.tex, 2 - B.tex, 3 - C.tex` rispettivamente sul documento finale avrò la parte 1 per prima, 2 per seconda e 3 per terza.
  - `nomefile` è un nome facoltativo, che non influisce in alcun modo nella compilazione. Un nome rappresentativo è consigliato
 
### Aggiungere le proprie modifiche al repository

Il commit delle modifiche deve essere eseguito in un branch a parte derivante da `develop`, in quanto non è possibile pushare su `develop` direttamente. A termine del proprio lavoro, è necessario aprire una [pull request](https://github.com/Polpetta/MobileProgrammingNotes/pulls), con la seguente configurazione:
- titolo: argomento aggigunto/modificato
- descrizione: cosa in sintesi è stato fatto (facoltativa)
- branch in cui mergiare: mettere *sempre* `develop`, e *mai* `master`

al termine di questa operazione, un verificatore si occuperà di controllare che il contenuto che avete scritto non contenga errori grammaticali/di contenuti, e poi la Pull Request verrà accettata, aggiungendo il vostro lavoro al repository.

