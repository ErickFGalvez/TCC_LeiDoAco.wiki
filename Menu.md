## Menu 

```
using UnityEngine;
using UnityEngine.UI;

public class Configuracoes : MonoBehaviour
{
    [Header("UI Elements")]
    public Slider volumeSlider;
    public Slider brightnessSlider;

    [Header("Settings")]
    public AudioSource mainAudioSource; // Referência ao AudioSource principal
    public CanvasGroup brightnessOverlay; // Camada para simular o ajuste de brilho

    private float defaultBrightness = 1.0f;

    void Start()
    {
        // Configurar sliders com valores padrão
        volumeSlider.value = PlayerPrefs.GetFloat("Volume", 1f);
        brightnessSlider.value = PlayerPrefs.GetFloat("Brightness", defaultBrightness);

        ApplyVolume(volumeSlider.value);
        ApplyBrightness(brightnessSlider.value);

        // Adicionar eventos aos sliders
        volumeSlider.onValueChanged.AddListener(ApplyVolume);
        brightnessSlider.onValueChanged.AddListener(ApplyBrightness);
    }

    void ApplyVolume(float value)
    {
        if (mainAudioSource != null)
        {
            mainAudioSource.volume = value;
        }
        PlayerPrefs.SetFloat("Volume", value); // Salvar o valor no PlayerPrefs
    }

    void ApplyBrightness(float value)
    {
        if (brightnessOverlay != null)
        {
            // Reduz a opacidade da camada para simular brilho
            brightnessOverlay.alpha = 1f - Mathf.Clamp01(value);
        }
        PlayerPrefs.SetFloat("Brightness", value); // Salvar o valor no PlayerPrefs
    }

    void OnDestroy()
    {
        // Remover os eventos para evitar erros
        volumeSlider.onValueChanged.RemoveListener(ApplyVolume);
        brightnessSlider.onValueChanged.RemoveListener(ApplyBrightness);
    }
}
```

### Explicação 