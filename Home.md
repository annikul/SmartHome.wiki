# Sovelluksen perusarkkitehtuuri

Sovellus koostuu Web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteen on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.


![Arkkitehtuuri](https://github.com/annikul/SmartHome/assets/122267866/7e2711b6-ef82-41b7-b3e4-e7b7a56abd4a)
