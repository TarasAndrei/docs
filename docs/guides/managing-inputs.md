---
icon: lucide/file-cog
---

# Managing Inputs

## Настройка Input System

Если в проекте используется **Unity Input System** - добавьте **соответствующий платформе** и **версии Unity проекта** пакет в папку `..\Packages` из папки с установленным SDK:

- Например, откройте `C:\Nintendo\Unity6000.3.27_LTS-NXAddon22.2.0-Unity6.3-SecurityUpdate\UnityForNintendoSwitch\Packages`
- Скопируйте папку `com.unity.inputsystem.switch@1.0.2`
- Откройте `C:\Work\Project_Name\Packages`
- Вставьте папку и дождитесь рекомпилляции проекта
- Проверьте чтобы в **Project Settings** > **Player** > **Other Settings** > **Controls** > **Supported Npad Styles** > были настройки **Full Key, Handheld, Joy Dual**

!!! note
    Если в проекте созданы глобальные настройки ввода в **Project Settings** > **Input System Package** > **Settings** > Добавьте в **Supported Devices** строки **Switch Controller (on Switch)** и **Switch Pro Controller**. Они будут отображаться в списке как **NPad** и **SwitchProControllerHID**.

    **Опционально**: добавьте по-необходимости **Gamepad**, **Keyboard**, **Mouse** и **Virtual Mouse**.

??? note "Пример вызова метода по нажатию на кнопку (связь с действием из Input Action)"

    ``` CSharp title="InputActionSample.cs" linenums="1"
    using UnityEngine;
    using UnityEngine.InputSystem;

    public sealed class InputActionSample : MonoBehaviour
    {
        [SerializeField] private InputActionReference _inputAction;
        
        private void OnEnable()
        {
            if (_inputAction == null) return;
            _inputAction.action.performed += SomeMethod;
            _inputAction.action.Enable();
        }
        
        private void OnDisable()
        {
            if (_inputAction == null) return;
            _inputAction.action.performed -= SomeMethod;
            _inputAction.action.Disable();
        }

        /// <summary>
        /// Receives the <see cref="InputAction.CallbackContext"/> from the bound action.
        /// Replace this body with your own logic.
        /// </summary>
        private void SomeMethod(InputAction.CallbackContext context)
        {
            Debug.LogError("<color=cyan>SomeMethod triggered</color>");
        }
    }
    ```

Если вы не работали с этим пакетом или не знакомы с основами кросс-платформенного ввода рекомендую посмотреть официальный туториал от Unity: :fontawesome-brands-youtube:{ .youtube } [YouTube](https://youtu.be/5tOOstXaIKE?si=GkKBFIcOye7RFGBV).

> Подробнее о Input System в [документации Unity](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/manual/ActionsEditor.html).

## Rewired Input System

Если в вашем проекте уже установлен ассет **Rewired** - добавьте **соответствующий платформе** и **версии Unity проекта** пакет (папку _Plugins_) в `..\Assets\Rewired`.

Далее, следуйте шагам, указанным в  [документации][Rewired Input]:

- Создайте сцену с названием `SplashScene`
- Добавьте пустой объект `LoadNDI` с `LoadNDI.cs`
- Добавьте `RewiredEventSystem.prefab` с `DontDestroyOnLoad.cs`
- Создайте `NintendoSwitchInputManager` нажатием на кнопку
- Измените **Supported Npad Styles** на **Nothing** в настройках **Player**
- Настройте в Rewired `Input Manager`, `Player`, `Actions` и `Maps`
- Присвойте **Rewired Player** соответствующие `Maps`
- Замените `Input.GetMouseButtonDown(0)` > `_player.GetButtonDown("Submit")`

[Rewired Input]: https://trello.com/c/KgRB46zb/42-rewired

???+ example "Пример расположения кнопок для Nintendo Switch"

    ![Rewired Gamepad](../assets/rewired-gamepad.png)

> Подробнее о настройке Rewired в [документации Rewired](https://guavaman.com/projects/rewired/docs/QuickStart.html).

### Интеграция Rewired в RCC

Если проект использует старые версии ассета [Realistic Car Controller] с **Rewired Input** - добавьте поддержку платформы **Nintendo Switch** по примеру из [документации](https://trello.com/c/40nJGa59/8-integration-rewired-to-rcc).

[Realistic Car Controller]: https://www.bonecrackergames.com/realistic-car-controller/

## Вибрация для контроллера

Вибрацию в играх с поддержкой **Unity Input System** как правило добавляют так:

``` CSharp
Gamepad.current.SetMotorSpeeds(0.25f, 0.75f);
```

> Подробнее в [документации Unity](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/manual/Gamepad.html#rumble).

??? note "Вызовите Vibrate() через контекстное меню для теста"

    ``` CSharp title="VibrationManager.cs" linenums="1"
    using System.Collections;
    using UnityEngine;
    using UnityEngine.InputSystem;

    public class VibrationManager : MonoBehaviour
    {
        [Header("Default Vibration Settings")]
        [Range(0f, 1f)] public float defaultLowFrequency = 0f;
        [Range(0f, 1f)] public float defaultHighFrequency = 0.45f;
        public float defaultDuration = 0.03f;

        private Coroutine _vibrationRoutine;

        /// <summary>
        /// Starts vibration with the same strength for both motors.
        /// </summary>
        public void Vibrate(float strength, float duration)
        {
            if (Gamepad.current == null) return;

            float clamped = Mathf.Clamp01(strength);
            if (_vibrationRoutine != null)
                StopCoroutine(_vibrationRoutine);

            _vibrationRoutine = StartCoroutine(VibrationRoutine(clamped, clamped, duration));
        }

        /// <summary>
        /// Starts vibration with different strengths for left and right motors.
        /// </summary>
        public void Vibrate(float leftStrength, float rightStrength, float duration)
        {
            if (Gamepad.current == null) return;

            float left = Mathf.Clamp01(leftStrength);
            float right = Mathf.Clamp01(rightStrength);

            if (_vibrationRoutine != null)
                StopCoroutine(_vibrationRoutine);

            _vibrationRoutine = StartCoroutine(VibrationRoutine(left, right, duration));
        }

        /// <summary>
        /// Starts vibration based on an animation curve (same for both motors).
        /// </summary>
        public void Vibrate(AnimationCurve curve)
        {
            if (Gamepad.current == null) return;

            if (_vibrationRoutine != null)
                StopCoroutine(_vibrationRoutine);

            _vibrationRoutine = StartCoroutine(VibrationCurveRoutine(curve));
        }

        /// <summary>
        /// Starts vibration using default values.
        /// </summary>
        [ContextMenu("Vibrate")]
        public void Vibrate()
        {
            if (Gamepad.current == null) return;

            if (_vibrationRoutine != null)
                StopCoroutine(_vibrationRoutine);

            _vibrationRoutine = StartCoroutine(VibrationRoutine(1f, 1f, defaultDuration));
        }

        /// <summary>
        /// Stops any active vibration immediately.
        /// </summary>
        public void StopVibration()
        {
            if (_vibrationRoutine != null)
            {
                StopCoroutine(_vibrationRoutine);
                _vibrationRoutine = null;
            }

    #if UNITY_PS5 && !UNITY_EDITOR
            UnityEngine.PS5.PS5Input.PadSetVibration(0, 0, 0);
    #else
            if (Gamepad.current != null)
                Gamepad.current.ResetHaptics();
    #endif
        }

        private IEnumerator VibrationRoutine(float leftStrength, float rightStrength, float duration)
        {
            Gamepad activeGamepad = Gamepad.current;
            if (activeGamepad == null) yield break;

    #if UNITY_PS5 && !UNITY_EDITOR
            UnityEngine.PS5.PS5Input.PadSetVibrationMode(0, UnityEngine.PS5.PS5Input.VibrationMode.Compatible);
            UnityEngine.PS5.PS5Input.PadSetVibration(0, (int)Mathf.Lerp(0, 1000, leftStrength * defaultLowFrequency),
                (int)Mathf.Lerp(0, 1000, rightStrength * defaultHighFrequency));
            yield return new WaitForSecondsRealtime(duration);
            UnityEngine.PS5.PS5Input.PadSetVibration(0, 0, 0);
    #else
            activeGamepad.SetMotorSpeeds(leftStrength * defaultLowFrequency, rightStrength * defaultHighFrequency);
            yield return new WaitForSecondsRealtime(duration);

            if (activeGamepad != null)
                activeGamepad.ResetHaptics();
    #endif
            _vibrationRoutine = null;
        }

        private IEnumerator VibrationCurveRoutine(AnimationCurve curve)
        {
            Gamepad activeGamepad = Gamepad.current;
            if (activeGamepad == null) yield break;

            float time = 0f;
            float duration = curve.keys.Length > 0 ? curve.keys[curve.length - 1].time : 1f;

            while (time < duration)
            {
                if (activeGamepad == null) yield break;

                float value = Mathf.Clamp01(curve.Evaluate(time));

    #if UNITY_PS5 && !UNITY_EDITOR
                UnityEngine.PS5.PS5Input.PadSetVibrationMode(0, UnityEngine.PS5.PS5Input.VibrationMode.Compatible);
                UnityEngine.PS5.PS5Input.PadSetVibration(0, (int)Mathf.Lerp(0, 1000, value),
                    (int)Mathf.Lerp(0, 1000, value));
    #else
                activeGamepad.SetMotorSpeeds(value * 1, value * 1);
    #endif
                time += Time.unscaledDeltaTime;
                yield return null;
            }

    #if UNITY_PS5 && !UNITY_EDITOR
            UnityEngine.PS5.PS5Input.PadSetVibration(0, 0, 0);
    #else
            if (activeGamepad != null)
                activeGamepad.ResetHaptics();
    #endif
            _vibrationRoutine = null;
        }

        private void OnDisable()
        {
            StopVibration();
        }
    }
    ```

### Частые проблемы

- **Бесконечная вибрация** при включении Паузы, когда `Time.timeScale = 0` (не срабатывает остановка вибрации через `Invoke`)
- Завершение вибрации не срабатывает в `Coroutine`, если для отсчета интервалов используются `WaitForSeconds` или `Time.deltaTime`
- `NullReferenceException` в **Unity Editor** при отсутствии подключенного контроллера

Решением является замена `Time.deltaTime` на `Time.unscaledDeltaTime`, `WaitForSeconds` на  `WaitForSecondsRealtime` или `Invoke` на `Coroutine`, с учетом сказанного ранее.

В некоторых случаях, когда зависимость от игрового времени не обязательна - можно сделать метод остановки вибрации асинхронным:

``` CSharp
private async void ResetHaptics()
{
    await Task.Delay(500);

    if (Gamepad.current == null) return;

    Gamepad.current.ResetHaptics();
}
```

## Попап Joy-Con Grip

Для отображения попапа с текстом `The Joy-Con Grip Accessory is Recommended when Playing` **при смене режима игры** (например, с `Handheld` на `Tabletop`) - добавьте пакет [`CheckNintendoInputSingleTMP.unitypackage`][Input Nintendo Check] в папку `..\Assets\_Nintendo`.

По-необходимости, дизайн `Warning_JOY-CON.prefab` можно поменять в соответствии с Figma. Найти его можно в папке проекта и далее `..\Assets\Resources`.

[Input Nintendo Check]: https://trello.com/c/AGXNzLx1/13-input-nintendo-check

### Частые проблемы

Если после установки пакета попап **не появляется**:

- Выставьте `Sort Order` для компонента `Canvas` на **32767** (в `Warning_JOY-CON.prefab`)
- Проверьте чтобы ничего не разрушало его в рантайме (`Resources.UnloadUnusedAssets()`)

## Фильтр матов в Input Field

Если в проекте есть возможность вписывать текст в `Input Field` - необходимо изменить его `ContentType` на `Alphanumeric` и реализовать фильтр для нецензурных слов.

Пример валидации ввода:

- Добавьте в проект [`NintendoCheckProfanity.cs`][Check Profanity]
- Вызовите метод `HasProfanity()` после подтверждения ввода
- Если метод возвращает `true`, очистите поле и покажите попап с ошибкой (например, `"Please avoid offensive words"`)

[Check Profanity]: https://trello.com/c/mCRuUhHb/4-online-multiplayer-network-check-check-profanity-loadndi-ndiloadmenu

??? note "Пример валидации текста"

    ``` CSharp
    public void OnSubmitInput(string text)
    {
        if (HasProfanity(text))
        {
            StartCoroutine(HandleProfanityDetected());
            return;
        }

        // Input OK, continue...
    }

    private bool HasProfanity(string input)
    {
        if (string.IsNullOrWhiteSpace(input)) return false;

    #if UNITY_SWITCH
        // Nintendo's profanity check (ngc library)
        if (!NintendoCheckProfanity.CheckProfanityWordsSample(input))
        {
            return true;
        }

        // Additional words from guideline 0075 for profanity
        string[] additionalBannedWords = { "warumoshi", "qxzq", "qxz" };
        string lowerInput = input.ToLowerInvariant();

        foreach (string word in additionalBannedWords)
        {
            if (lowerInput.Contains(word))
            {
                return true;
            }
        }

        return false;
    #else
        string[] bannedWords = { "badword1", "badword2", "badword3" };
        string lowerInput = input.ToLowerInvariant();

        foreach (string word in bannedWords)
        {
            if (lowerInput.Contains(word))
            {
                return true; // Profanity detected
            }
        }

        return false; // Clean text
    #endif
    }

    private IEnumerator HandleProfanityDetected()
    {
        roomNameInputField.text = string.Empty;
        invalidSessionPopUp.SetActive(true);

        yield return new WaitForSecondsRealtime(1.5f);

        invalidSessionPopUp.SetActive(false);
    }
    ```

??? example "Пример настройки Input Field (TMP)"

    ![Input Field](../assets/input-field.png)

## Отключение Touch Screen

Чтобы отключить сенсорный экран:

- Перейдите в **Edit** > **Project Settings** > **Player**
- Откройте раздел **Other Settings** на нужной платформе
- Пролистайте вниз до **Controls** и отключите чекбокс `Enable Touch Screen`
- Закройте редактор **Unity** и сделайте коммит (_ProjectSettings.asset_)