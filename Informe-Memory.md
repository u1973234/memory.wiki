# INICI

Per començar la pràctica, vaig llegir-me el guió i començar a plantejar i possar les issues al GitHub. Acte seguit, vaig descarregar el codi pertinent de teoria i implementar-ho en aquest nou repositori. Per tant, ja tenia tot preparat per començar a desenvolupar la pràctica.

# ESTIL I MENÚ

Començant pel principi, vaig reorganitzar l'index.html per tal de que fos exactament com es demanava al guió. Vaig eliminar opcions que estaven presents del codi del moodle que no es necessitaven i afegir els nous. Després, vaig donar-li un estil amb CSS diferent a l'utilitzat en anteriors pràctiques que hem va resultar més adient per un memory.

# ADAPTAR VUE A PHASER

Per tal de fer aquest pas, vaig repasar els codis del funcionament del joc de Vue i el de Phaser, incomplet. Ajudant-me també amb la documentació d'internet, vaig començar per la part de detectar nombre de cartes i dificultat sense gaire problema. Al moment de mostrar uns segons les cartes a començament de partida vaig requerir més temps ja que no sabia com cridar una funció amb retard i que aquesta pogués utilitzar objectes de Phaser. Vaig terminar fixant-me en que una function arrow podria servir i efectivament va solucionar el problema, sense enrecordar-me abans per falta de familiaritat amb aquestes.

# NOVES CARACTERÍSTIQUES

Amb fer que les cartes fossin aleatòries, vaig trobar documentació per internet de la funció de Phaser Shuffle, que directament ho fa amb un array. Amb fer que les cartes es mostressin un segón a l'haber fallat vaig tenir més baralla, ja que hem va costar tornar a amagar només les cartes que encara no habien estat destapades. Al final vaig optar per eliminar les cartes encertades al no necessitar-se més, podent amagar i mostrar sense problema totes les altres cartes al mateix temps.

# NOU MODE

Vaig començar creant un nou menú per seleccionar entre el mode fet anterior-ment i el mode infinit. Vaig decidir fer els dos jocs en scripts diferents per tal de més claredat i senzillesa. La manera que vaig pensar per tal d'implementar-ho va ser amb el localStorage, el qual emmagatzema els canvis d'una partida a una altre. Cada vegada que guanya el jugador, es guarda al local storage un augment de dificultat i es torna a cridar al joc, això fins perdre.

# RÀNQUING

Finalment, on més entrebancs he tingut ha estat amb el rànquing, el qual no he estat capaç de fer funcionar bé. Amb l'ajuda del localStorage he volgut anar guardant els diferents jugadors i les seves puntuacions i mostrar-ho a la web amb l'ajuda de JavaScript. Per tant vaig fer canvis en el mode infinit per anar guardant aquesta informació. Tot i això, no he pogut aconseguir mostrar els jugadors satisfàctoriament, encara que no dona cap error de compilació. 

# CONCLUSIONS

Phaser hem sembla una eina molt més còmode que Vue per la implementació de jocs i m'he acostumat més fàcilment del que imaginava. Els entrebancs que he tingut han estat en part per falta de comoditat amb JavaScript, segurament perque personalment no és un llenguatge que m'agradi massa. Tot i això, menys amb la part del rànquing, he obtingut resultats satisfactoris amb el joc.

