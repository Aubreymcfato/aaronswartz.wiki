Spazio di collaborazione e aggiornamento per l'ebook di tributo ad Aaron Swartz. Maggiori info (e i download) [qui](http://aaronswartztributo.tumblr.com/).

## Come contribuire

### Per rilettori

* Fate login su GitHub (se non avete un account, registratevi in alto a destra)
* Tornate sul progetto e cliccate [qui](https://github.com/Aubreymcfato/aaronswartz/blob/master/SUMMARY.md).
* Siete all'interno dell'Indice del libro. Scegliete una pagina da modificare e correggere, fatelo cliccando sull'icona della matita, poi salvate. 
* Yuppii! 
* Continuate con un'altra pagina.

### Per smanettoni

Usiamo [GitBook](https://github.com/GitbookIO/gitbook) per generare automaticamente l'ebook e il [sito statico](aubreymcfato.github.io/aaronswartz/).

Dopo aver installato GitBook, per generare l'epub è sufficiente lanciare il comando `gitbook epub` dal branch `master`.

Per generare il sito navigabile è invece sufficiente il comando `gitbook build --output=./gh-pages`. In questo modo verrà generato nella sottocartella `gh-pages` e sarà navigabile. Per aggiornare il branch `gh-pages` del proprio repo e vedere al volo le meraviglie dell'aggiornamento, usate il comando `git subtree push --prefix gh-pages origin gh-pages`.