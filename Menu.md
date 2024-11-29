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

### Configurações de Volume e Brilho

Este script é utilizado para gerenciar as configurações de volume e brilho do jogo. Ele permite ajustar esses parâmetros através de sliders na interface do usuário e salva as preferências do jogador para que sejam carregadas automaticamente nas próximas sessões.

---

#### Funcionalidades

Controle de Volume:

Ajusta o volume de um AudioSource principal.

Salva o nível de volume usando o sistema de persistência PlayerPrefs.

Controle de Brilho:

Simula o ajuste de brilho alterando a opacidade de uma camada (CanvasGroup).

Também salva o nível de brilho em PlayerPrefs.

---

#### Persistência de Configurações:

O volume e o brilho são recuperados automaticamente ao iniciar o jogo.

---

#### Estrutura do Código

Variáveis Públicas

UI Elements:

volumeSlider: Slider para ajustar o volume.

brightnessSlider: Slider para ajustar o brilho.


Settings:

mainAudioSource: Referência ao AudioSource para controlar o volume.

brightnessOverlay: Referência ao CanvasGroup usado para simular o brilho.

---

#### Métodos Importantes

1. Start():

Carrega as configurações salvas em PlayerPrefs.

Configura os sliders com os valores recuperados.

Adiciona eventos para ajustar volume e brilho em tempo real.

2. ApplyVolume(float value):

Ajusta o volume do AudioSource.

Salva o valor no PlayerPrefs.

3. ApplyBrightness(float value):

Ajusta a opacidade da camada de brilho.

Salva o valor no PlayerPrefs.

4. OnDestroy():

Remove os listeners dos sliders para evitar erros ao destruir o objeto.

## cod2
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class MenuPrincipalManager : MonoBehaviour
{
    [SerializeField] private GameObject painelMenuInicial;
    [SerializeField] private GameObject painelOpcoes;
    [SerializeField] private GameObject painelCreditos; // Novo painel de créditos

    public void Jogar()
    {
        SceneManager.LoadScene("fase1");
    }

    public void AbrirOpcoes()
    {
        painelMenuInicial.SetActive(false);
        painelOpcoes.SetActive(true);
    }

    public void FecharOpcoes()
    {
        painelOpcoes.SetActive(false);
        painelMenuInicial.SetActive(true);
    }

    public void AbrirCreditos()
    {
        painelMenuInicial.SetActive(false);
        painelCreditos.SetActive(true);
    }

    public void FecharCreditos()
    {
        painelCreditos.SetActive(false);
        painelMenuInicial.SetActive(true);
    }

    public void SairJogo()
    {
        Debug.Log("Sair do Jogo");
        Application.Quit();
    }
}
```
### Explicação 

## Video do menu em funcionamento 