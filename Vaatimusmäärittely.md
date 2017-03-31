TTOS0100 Kurssin harjoitustyö

# Vaatimusmäärittely

## Sisällysluettelo

* [Johdanto](#johdanto)
* [Palvelukuvaus](#palvelukuvaus)
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-ja-profiilikuvaukset)
* [Asiakaspolut](#asiakaspolut)
* [Yleiset käyttötapaukset](#yleiset_k%C3%A4ytt%C3%B6tapaukset)
* [Touchpoint-kuva](#touchpoint-kuva)
* [Yleiset toiminnalliset vaatimukset](#yleiset-toiminnalliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#yleiset-ei-toiminnalliset-vaatimukset)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-ominaisuudet)
* [Testitapaukset](#testitapaukset)
* [MockUp-prototyyppi](#mockup-prototyyppi)

## Johdanto
Asiakas (Karo) on tilannut opinnäytetyöpalvelu -järjestelmän, jonka avulla voisi helposti, nopeasti ja sähköisesti toteuttaa JAMKin opinnäytetöiden arviointia ja valmistelua.

## Palvelukuvaus
Tehtäväksi on langennut suunnitella palvelu, jonka tarkoitus olisi sähköistää eli nykyaikaistaa opinnäytetöiden arviointiprosessi ja sen keskeiset vaiheet. 

## Asiakastarina

Opiskelija saa valtavan hien, veren, kyyneleiden ja tuskan jälkeen opinnäytetyönsä siihen pisteeseen, että se on hänen mielestään valmis arvioitavaksi. Opiskelija lähettää työnsä opinnäytetyön ohjaajalle, joka taas puolestaan lähettää työstä kopiot niin ohjaajille kuin myös vertaisille arvioitavaksi. Opiskelija tekee työstään myös itsearvioinnin. Aika kuluu, kunnes eräänä päivänä opiskelija saa tietää työnsä lopullisen arvosanan.

## Sidosryhmät ja profiilikuvaukset

### Sidosryhmäkartta

![https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.html#R3Vldb5swFP01SNtDKzCBhseStpu0VZ2Uat2eIgcccGuwZ0w%2B9utnwCRgN10UJWmVSmnN8fW17znX9qWx3FG2%2FMIhS%2B9pjIgF7HhpuTcWAM4A%2BPJPhawaxA8UkHAcK6MNMMZ%2FkQJthZY4RkXPUFBKBGZ9MKJ5jiLRwyDndNE3m1HSn5XBBBnAOILERJ9wLNIGHbZhVfhXhJO0ndnxg6ZnCqOXhNMyV%2FNZwJ3VP013BltfKtAihTFddCD31nJHnFLRtLLlCJGK25a2Ztzdlt71ujnKxU4D7OAKIADdq1kQQNe%2BcBsPc0hKxcUDY5jAwgI%2BkS7DGM9lM6maLTTlOiIn7NnVoYpVSy%2FOav7DVGREIo5sEjhFJFyzN6KE8tq45c8N1agbnCXSP8FT%2BTsimE0gF7LJEGVyAnD3RPkL4pN7mE8cMFzKzyXLExUX4gItt5LlrCWQqY1ohgRfSZN2gK1UU1kNPPW86OSIgtJOerQYVFmZrD1vlJENJc6OQg0NoR6lTPAZnpjtEc0LwctIYJpPjka9p1HvvyPzgblF0ueGefsTZUgI2f58YhnGJRZH4N3%2FSCnf3g4flPlQrurIab9%2Bfhf6HYNZFMtrUz1SLlKa0ByS2w0a1vSiyqXdVwAtsfhVwZeeevqtep6ljitVE8BSUAltfH%2BnlCm7ZjXVEt5mV66YljxCW8JSN56APEHiLRtTJY4IFHjen%2F%2BwnAMj5b%2FRkpSiLOawEBDOT33ej1FUcixW8qzPDn7cgA90zDtmKfRTxgZxAfkcU3zym%2FYO8uwol6vO%2BvueMp5Be1tVzqiMp0u4%2F6ekbcdFUZ8Y19LAuWLLTWdV%2F8OoP%2BARpjJ7uzZNpfrAcJ5bI9e6HqwEEquqGfoMkjkiZae4bVaypbqVAcr3lCoPZHXPKjAitJTxhosUCzRmzWoW8tWpnyuHkHKo3deuKSUYvKKl4x1FTLNKNenK4%2Bvqla3mCRYFjl5j5f%2FHvMlJJ2bvlZBbbOdTXM3wg%2BI6D7dQPvA1JpvbR43qvotpjly378jV91dzRRmOalXWYe8plFnUnp9QjsYv2FMoXXHD0RGFaqc6a6E0fh19I%2By8o8CW0%2FAUQjnnL5Sn7Sgn2FOogX5tDU4olFlin59QgXZiOXsK5el3lO7omEKZBfn5CaXtqMHeO8rXHNmHEko%2Bbv4%2F3ZhvvgRwb%2F8B](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.html#R3Vldb5swFP01SNtDKzCBhseStpu0VZ2Uat2eIgcccGuwZ0w%2B9utnwCRgN10UJWmVSmnN8fW17znX9qWx3FG2%2FMIhS%2B9pjIgF7HhpuTcWAM4A%2BPJPhawaxA8UkHAcK6MNMMZ%2FkQJthZY4RkXPUFBKBGZ9MKJ5jiLRwyDndNE3m1HSn5XBBBnAOILERJ9wLNIGHbZhVfhXhJO0ndnxg6ZnCqOXhNMyV%2FNZwJ3VP013BltfKtAihTFddCD31nJHnFLRtLLlCJGK25a2Ztzdlt71ujnKxU4D7OAKIADdq1kQQNe%2BcBsPc0hKxcUDY5jAwgI%2BkS7DGM9lM6maLTTlOiIn7NnVoYpVSy%2FOav7DVGREIo5sEjhFJFyzN6KE8tq45c8N1agbnCXSP8FT%2BTsimE0gF7LJEGVyAnD3RPkL4pN7mE8cMFzKzyXLExUX4gItt5LlrCWQqY1ohgRfSZN2gK1UU1kNPPW86OSIgtJOerQYVFmZrD1vlJENJc6OQg0NoR6lTPAZnpjtEc0LwctIYJpPjka9p1HvvyPzgblF0ueGefsTZUgI2f58YhnGJRZH4N3%2FSCnf3g4flPlQrurIab9%2Bfhf6HYNZFMtrUz1SLlKa0ByS2w0a1vSiyqXdVwAtsfhVwZeeevqtep6ljitVE8BSUAltfH%2BnlCm7ZjXVEt5mV66YljxCW8JSN56APEHiLRtTJY4IFHjen%2F%2BwnAMj5b%2FRkpSiLOawEBDOT33ej1FUcixW8qzPDn7cgA90zDtmKfRTxgZxAfkcU3zym%2FYO8uwol6vO%2BvueMp5Be1tVzqiMp0u4%2F6ekbcdFUZ8Y19LAuWLLTWdV%2F8OoP%2BARpjJ7uzZNpfrAcJ5bI9e6HqwEEquqGfoMkjkiZae4bVaypbqVAcr3lCoPZHXPKjAitJTxhosUCzRmzWoW8tWpnyuHkHKo3deuKSUYvKKl4x1FTLNKNenK4%2Bvqla3mCRYFjl5j5f%2FHvMlJJ2bvlZBbbOdTXM3wg%2BI6D7dQPvA1JpvbR43qvotpjly378jV91dzRRmOalXWYe8plFnUnp9QjsYv2FMoXXHD0RGFaqc6a6E0fh19I%2By8o8CW0%2FAUQjnnL5Sn7Sgn2FOogX5tDU4olFlin59QgXZiOXsK5el3lO7omEKZBfn5CaXtqMHeO8rXHNmHEko%2Bbv4%2F3ZhvvgRwb%2F8B)

## Asiakaspolut

## Yleiset käyttötapaukset

## Touchpoint-kuva

## Yleiset toiminnalliset vaatimukset

## Yleiset ei-toiminnalliset vaatimukset

## Tärkeimmät ominaisuudet

## Testitapaukset

## MockUp-prototyyppi

##


#### Tiedot

![](https://scontent.xx.fbcdn.net/v/t1.0-1/c0.0.160.160/p160x160/13418757_1399813753378887_7878252211305015948_n.jpg?oh=e011a2e84d9204dfecd47160852115a2&oe=59097D57)

* Puurtsa
* Versionumero 0.1
* [Linkki vaatimusmäärittelyyn](vaatimusmaarittely)
* [Linkki esimerkkivaatimusmäärittelyyn] (vaatimusmaarittely2)