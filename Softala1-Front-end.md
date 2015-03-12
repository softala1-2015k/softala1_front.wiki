# CSS-arkkitehtuuri:
Alla lyhyesti css-arkkitehtuurista, osoitteesta https://smacss.com löytyy lisäinfoa.

CSS-tiedostot jaetaan kansioihin niiden toiminnallisuuden mukaan. Tarkoitus on pitää css-koodi mahdollisimman *modulaarisena ja ylläpidettävänä.*

CSS-kansion juuressa on yleinen style.css-tiedosto johon tuodaan **@import**:lla muut css-tiedostot. Joka kansiossa on kansion nimeä vastaava css-tiedosto johon uudet css-tiedostot lisätään @import:lla. 

Kansio    | Selite
------    | ------
1-utils   | erilaisille työkaluille <br> esim. bootstrap-theme.css
2-base    | toplevel elementit <br> käytännössä sellaiset joilla ei ole id:tä eikä classname:a <br> esim. input, button, p, a, jne. tässä tapauksessa myös yleiset bootstrap overridet
3-layout  | isot layout elementit esim. header, sivupalkit, footer
4-modules | css-modulit, eli kaikki uudelleenkäytettävä css-koodi
5-state   | elementit joilla voi olla erilaisia tiloja esim. piilotettu/ei piilotettu

Esim. teet tiedotteet.css modulin kansioon "4-modules" ja lisäät sen samassa kansiossa olevaan modules.css tiedostoon: <br>
@import "tiedotteet.css";

***