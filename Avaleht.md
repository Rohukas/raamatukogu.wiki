Avaleht on veebilehe peamine leht, kust saab teada lugemise headest külgedest.

Avalehel on ka kaks nuppu, millega saab registreerida ennast lugejaks ja tutvuda populaarseimate raamatutega.

Lisaks on avalehel lahtiolekuajad, kontaktikast ja teenuste tabel. Kontaktikast on väga lihtsustatud kujul saadud lehelt [Codepen.io](https://codepen.io/CrocoDillon/pen/kMmWEK). _Placeholder_ tekstid on viide A. H. Tammsaare romaanile "Tõde ja õigus".

![image](https://user-images.githubusercontent.com/23283668/205648960-c779568e-5e08-4848-b084-fffcb11e6e1d.png)


### Teadete riba
Teadete kuvamiseks on olemas horisontaalne keritav riba. Postritele vajutades avanevad need suuremalt. See funktsionaalsus on saadud lehelt [Codepen.io](https://codepen.io/ongtiffany/pen/BoOeQV). Põhimõte on luua peidetud _lightbox_ iga postri jaoks, mis siis näidatakse, kui postrile vajutatakse.


Teadete lisamiseks tuleb luua uus `<figure>`, lisada postri pilt kausta `images/events/` ning luua _lightbox_. Element `<figure>` on näiteks selline
```
<figure>
  <a href="#event1"><img src="images/events/event_1.jpg"></a>
  <figcaption>Rello otsib uusi lauljaid!</figcaption>
</figure>
```
mille _lightbox_ on
```
<div class="lightbox-target" id="event1">
  <img src="images/events/event_1.jpg" alt="Rello otsib uusi lauljaid!">
  <a class="lightbox-close" href="#"></a>
</div>
```
ja näeb välja kui

![image](https://user-images.githubusercontent.com/23283668/205645172-449be366-d94f-4782-acdb-4f8e73ec3e1a.png)

