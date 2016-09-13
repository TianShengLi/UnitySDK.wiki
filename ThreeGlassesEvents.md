## Clsss ThreeGlassesEvents

#### Event Listener
  1. HMD rotation

    ##### static HeadRotEvent

    ```csharp
    void OnEnable()
    {
        ThreeGlassesEvents.HeadRotEvent += UpdateRotation;
        ......
    }

    void OnDisable()
    {
        ThreeGlassesEvents.HeadRotEvent -= UpdateRotation;
        ......
    }

    void UpdateRotation(Quaternion rotation)
    {
        ......
    }

    ```

  2. HMD position

  ##### static HeadPosEvent

  ```csharp
  void OnEnable()
  {
      ThreeGlassesEvents.HeadPosEvent += UpdatePosition;
      ......
  }

  void OnDisable()
  {
      ThreeGlassesEvents.HeadPosEvent -= UpdatePosition;
      ......
  }

  void UpdatePosition(Vector3 pos)
  {
      ......
  }
  ```
