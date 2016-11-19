>>> On Break

***

• Pattern : <code>on break [of %material%]</code>

• Description : Cet événement est appelé lorsqu'un joueur vient à casser un bloc !

• Expressions récupérées : 

  - `event-block` : Bloc qui a été cassé !
  - `event-location` : Location où le bloc a été cassé !
  - `event-world` : Monde où le bloc a été cassé !

• Exemple : 

```
on break:
    if event-block is a diamond ore:
        broadcast "&b%player% &aa trouvé du diamant !"
```


