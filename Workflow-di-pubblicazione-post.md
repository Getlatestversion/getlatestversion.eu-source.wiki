# Processo di pubblicazione di un post

1. Creare una nuova branch per il post, se possibile usate il formato autore/nomeBranch cosi si capiscono le branch aperte per autori
1. Creare un issue o collegare un issue esistente in modo da dare contesto al post
1. Una volta scritto il post fare una PR dalla vostra branch verso master

**Ricordate che potete usare il campo *publishDate* per stabilire la data di pubblicazione**
**Ricordate di togliere draft: true dal post**. Usando branch potreste anche evitare di metterlo del tutto.

Una volta che la PR è aperta viene fatto un processo di review che porta alla pubblicazione stessa del post.
Le regole generali sono

- @MattVSTS reviewer obbligatorio per l'inglese (opz @giuliov )
- Almeno un ulteriore altro Approver
- La PR viene approvata con squash merge
- Aggiungere rilancio su Twitter alla pubblicazione automatizzata (che scatta dopo il merge)
prima o poi automatizzeremo altri rilanci (es. Facebook)

Una volta che la branch è in master, se si vuole correggere il post procedere ad una ulteriore pull request di correzione.
