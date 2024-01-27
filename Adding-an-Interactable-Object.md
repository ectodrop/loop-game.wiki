When creating an object that you want the player to interact with first add it to the "Interactable" user layer and give it a collider.
![image](https://github.com/ectodrop/loop-game/assets/40843847/7831f859-17ee-4159-a056-1802e212289b)


All Interactable Objects should have a Monobehaviour that Implements "IInteractable"
![image](https://github.com/ectodrop/loop-game/assets/40843847/275ad14d-b175-4ab8-8a68-4d936b5b6feb)

Optional: InteractableObject script is a Monobehaviour superclass that has some useful fields that most interactable objects should have.
