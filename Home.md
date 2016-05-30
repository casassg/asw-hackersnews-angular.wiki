# Disseny intern Hackernews Angular app

## Components

Tal i com vam establir a la primera entrega, definim el següent domini de l’aplicació:     
![Models](https://github.com/casassg/asw-hackersnews-angular/raw/master/images/models.png)     
En base a aquest model, per tal de consumir les diferents funcionalitats implementades a l’API, definim dos services per establir les comunicacions mitjançant les diferents crides: ContributionService i UserService.    
![Services](https://github.com/casassg/asw-hackersnews-angular/raw/master/images/services.png)    
Els diferents components implementats per consumir aquestes funcionalitats i generar el client són els següents:   
**AppComponent** → component principal de l’aplicació. Defineix el template del menú per accedir a les diferents funcionalitats (llistat d’asks, urls…) així com la configuració de rutes i el login i logout d’usuari.   
**NewestComponent** → es comunica amb el ContributionService, mostra un llistat de posts de tipus url.    
**AskComponent** → de la mateixa manera que el NewestComponent, però amb llistat de posts de tipus ask.    
**SubmitComponent** → genera el formulari i es comunica amb el ContributionService per enviar les dades obtingudes al form per generar un nou post.    
**ReplyComponent** → es comunica amb el ContributionService per mostrar la informació d’un comentari i generar-ne la rèplica a través d’un form.     
**ContributionDetailComponent** → genera la informació de discussió d’un post obtenint les dades del ContributionService (informació del post, comentaris, rèpliques dels comentaris…) i permet comentar sobre el mateix.   
**UserComponent** → es comunica amb el UserService per mostrar les dades d’un usuari.   
**MeComponent** → de la mateixa manera que el UserComponent, permet visualitzar les dades de l’usuari actual i modificar-les.
![Components](https://github.com/casassg/asw-hackersnews-angular/raw/master/images/components.png)     

## Autentificació     

Per tal de incloure la autentificació de la aplicació hem creat una nova funció en el servidor de Ruby on Rails mapejada a la url /angular que passant-li un redirect_url com a paràmetre fa el login del usuari i retorna el seu token com a paràmetre cap a la url especificada previament. Això implica que la aplicació que usa la API només té el token al prinicipi, se li dona via redirect de la aplicació principal. Aquest aïllament ajuda a la seguretat de les dades del usuari, ja que el nom de usuari i password no es passen des de la aplicació externa en cap moment. Aquest tipus de autentificació es semblant a una de les alternatives de Oauth 2.0, canviant el fet de que en lloc de donar un token temporal per accedir al AccesToken obtens el AccessToken directament. Un cop retornat el token es guarda en component global (TokenKeeper) que després es podrà injectar als corresponents services. A la vegada també es crea una cookie per guardar el token en el navegador perquè l’usuari no hagi de fer login en cas de que hagi de recarregar la pagina.     
![Auth](https://github.com/casassg/asw-hackersnews-angular/raw/master/images/auth.png)    

## Processament de peticions

Quan l’usuari genera un dels esdeveniments definits al document HTML d’un dels components (p.e., el submit d’un formulari), es crida al mètode corresponent declarat al propi component. Aquest mateix component, que previament ha importat els serveis que necessitava per processar les peticions (en el nostre cas, únicament ContributionService o UserService, en funció del cas), crida a la funcionalitat definida al servei.   
Un cop el servei ha rebut la petició, aquest s’encarrega de generar la crida a l’API amb la informació rebuda. Aquesta crida, que es realitza de forma asíncrona, genera els resultats pertinents, i un cop finalitzada, retorna la resposta rebuda de l’API (ja sigui el resultat esperat o un error).     
El component rep el resultat, i en funció de la funcionalitat definida processa i realitza les operacions, comprovacions i accions pertinents.    

![Asks](https://github.com/casassg/asw-hackersnews-angular/raw/master/images/getAsks.png)     
![Submit](https://github.com/casassg/asw-hackersnews-angular/raw/master/images/submit.png)      