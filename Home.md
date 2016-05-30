# Disseny intern Hackernews Angular app

## Components

Tal i com vam establir a la primera entrega, definim el següent domini de l’aplicació:     
//IMATGE 1
En base a aquest model, per tal de consumir les diferents funcionalitats implementades a l’API, definim dos services per establir les comunicacions mitjançant les diferents crides: ContributionService i UserService.    
//IMATGE 2

Els diferents components implementats per consumir aquestes funcionalitats i generar el client són els següents:   
**AppComponent** → component principal de l’aplicació. Defineix el template del menú per accedir a les diferents funcionalitats (llistat d’asks, urls…) així com la configuració de rutes i el login i logout d’usuari.   
**NewestComponent** → es comunica amb el ContributionService, mostra un llistat de posts de tipus url.    
**AskComponent** → de la mateixa manera que el NewestComponent, però amb llistat de posts de tipus ask.    
**SubmitComponent** → genera el formulari i es comunica amb el ContributionService per enviar les dades obtingudes al form per generar un nou post.    
**ReplyComponent** → es comunica amb el ContributionService per mostrar la informació d’un comentari i generar-ne la rèplica a través d’un form.     
**ContributionDetailComponent** → genera la informació de discussió d’un post obtenint les dades del ContributionService (informació del post, comentaris, rèpliques dels comentaris…) i permet comentar sobre el mateix.   
UserComponent → es comunica amb el UserService per mostrar les dades d’un usuari.   
**MeComponent** → de la mateixa manera que el UserComponent, permet visualitzar les dades de l’usuari actual i modificar-les.   
