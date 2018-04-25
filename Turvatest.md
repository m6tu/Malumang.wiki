Mängu lõppedes kuvatakse mängule kulunud aeg console.log(this.elapsed). Proovisime enne aja andmebaasi saatmist this.elapsed väärtust muuta. Muutmine ebaõnnestus, sest this.elapsed on mängulõppedes undefined mitte enam reaalselt kulunud aeg ning selle muutmine ei anna soovitud tulemust andmebaasi valeandmeid saatmiseks. 


Proovisime ka üleslaetud andmeid läbi URLi http://localhost:8080/scores/add muuta. Sätestuste kaudu kuvatakse meile järgnev error: There was an unexpected error (type=Method Not Allowed, status=405). Request method 'GET' not supported.
Ehk läbi URLi ei saa andmebaasis olevaid andmeid mõjutada ega juurde lisada.

Mängus on kõik pildid pandud this.tileList array'sse, mis annaks mängijale võimaluse teada kõikide piltide asukohti kui ta näeks seda arrayd. Proovisime console.log'i abil kuvada arrayd, kuid tulemuseks andis undefined ehk selline mängus cheatimine pole võimalik