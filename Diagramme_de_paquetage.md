# Diagramme de paquetages (package)

```plantuml
@startuml
left to right direction
  package "Vues" {
    
  }
  package "Modèle" {
	
  }
  package "Console" {

  }
  package "Persistance" {
	[LoaderStub] ..> [IUserDataManager]
    [LoaderStub] ..> [IMonsterDataManager]
    [LoaderJson] ..> [IUserDataManager]
    [LoaderJson] ..> [IMonsterDataManager]
    [LoaderXML] ..> [IUserDataManager]
    [LoaderXML] ..> [IMonsterDataManager]
    [MonsterManager] ..> [IMonsterDataManager]
    [UserManager] ..> [IUserDataManager]
    
  }
  package "Tests"{
  
  }

  Vues ..> Modèle
  Vues ..> Persistance
  Console ..> Modèle
  Console ..> Persistance
  Persistance ..> Modèle
  Tests ..> Modèle
@enduml
```

Notre solution contient 5 projets : Les **Vues**, la **Console**, le **Modèle** (nommé Model), les **Tests** et la **Persistance**. 
Notre modèle contient les bibliothèques de classes de la solution. La console, qui permet de tester nos classes, *dépend* donc du modèle pour fonctionner. Aussi, la vue utilise le modèle pour permettre à l'utilisateur d'interagir avec la vue, et que celle-ci lui réponde. C'est pourquoi la vue *dépend* aussi du modèle.