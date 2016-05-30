![getAsks](https://drive.google.com/open?id=0B-M_dA74NySeN2VCRXRRX3RGdUU)[getAsks](https://drive.google.com/open?id=0B-M_dA74NySeN2VCRXRRX3RGdUU)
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
**UserComponent** → es comunica amb el UserService per mostrar les dades d’un usuari.   
**MeComponent** → de la mateixa manera que el UserComponent, permet visualitzar les dades de l’usuari actual i modificar-les.   

## LogIn i apiKey

## Processament de peticions

Quan l’usuari genera un dels esdeveniments definits al document HTML d’un dels components (p.e., el submit d’un formulari), es crida al mètode corresponent declarat al propi component. Aquest mateix component, que previament ha importat els serveis que necessitava per processar les peticions (en el nostre cas, únicament ContributionService o UserService, en funció del cas), crida a la funcionalitat definida al servei.   
Un cop el servei ha rebut la petició, aquest s’encarrega de generar la crida a l’API amb la informació rebuda. Aquesta crida, que es realitza de forma asíncrona, genera els resultats pertinents, i un cop finalitzada, retorna la resposta rebuda de l’API (ja sigui el resultat esperat o un error).     
El component rep el resultat, i en funció de la funcionalitat definida processa i realitza les operacions, comprovacions i accions pertinents.    

///IMATGES 3,4 5