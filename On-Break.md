>>> On Break

***

• Pattern : <code>on break [of %material%]</code>

• Description : Cet événement est appelé lorsqu'un joueur vient à casser un bloc !

• Expressions récupérées : 

  - <code>event-block</code> : Bloc qui a été cassé !
  - <code>event-location</code> : Location où le bloc a été cassé !
  - <code>event-world</code> : Monde où le bloc a été cassé !

• Exemple : 

  - <code>on break:</code>.
  - <code>    if event-block is a diamond ore:</code>.
  - <code>        broadcast "&b%player% &aa trouvé du diamant !"</code>.


