## Clsss ThreeGlassesPay

#### Pay Component

###### Attributes

  1. AppKey

  *Type*: string

  *Value*: You VRSHOW app key

  2. EnablePayment

  *Type*: bool

  *Value*: Enable pay check

  3. EnableQuit

  *Type*: bool

  *Value*: Not to buy the game quit

  4. PayFailedEvent

  *Type*: UnityEvent

  *Value*: Pay failed event

  ```csharp
  void Awake()
  {
      ThreeGlassesPay pay = GameObject.FindObjectOfType<ThreeGlassesPay>();
      if(pay != null)
      {
        pay.PayFailedEvent.AddListener(
            () => { });
      }

  }

  ```
