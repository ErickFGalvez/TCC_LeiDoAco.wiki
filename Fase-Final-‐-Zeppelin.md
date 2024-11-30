# Design
Sendo a ultima fase final, ironicamente ela e uma das menores fases. Além disso e a segunda fase em que e feito em duas partes só, sendo uma um "parkour" entre plataformas e depois somente a batalha contra o "Duque". As únicas entidades na parte do Chefão final fase são o protagonista e o "Duque", uma única caixa de munição no meio (Explicação na fase anterior) e só. Na primeira parte não há inimigos, sendo o único desafio as plataformas.<br>
Ao se aproximar de Duque, um diálogo surge e depois de alguns textos ele se encerra, iniciando a batalha(quando o Chefão final e derrotado um ultimo diálogo aparece, e ao acabar o mesmo método para trocar de cena e ativado, mudando para os créditos).
### Zepelim
Esta fase e simples, não há inimigos e o único objetivo e chegar ao outro lado. Se o o jogador cair nos espinhos ele morre e a Tela de morte aparece. Há uma caixa de munição numa das plataformas e ao chegar ao final, o método para trocar de cena e ativado baseado na colisão e o personagem e transferido para a próxima parte.<br>
![redcarpet](https://github.com/user-attachments/assets/cbdb4e95-9fa0-4ac0-8fa6-c04f7fab0dba)
### Red Carpet
![carpetboss](https://github.com/user-attachments/assets/e3e35949-4c7c-4642-b939-257cc99ead5e)

## Duque Holiday(Chefão Final)
Depois do diálogo, ele inicia as animações de ataque e realiza uma estocada contra o protagonista. Após uma sequencia de estocadas, ele abre seu guarda chuva e voa sobre a fase lançando bombas contra o protagonista, até pousar e voltar sua sequência de estocadas, sendo esses os seus dois principais ataques.
![Duque_Ataque1](https://github.com/user-attachments/assets/69ecb787-8daf-4c40-b981-df0ba763f727)
### Movimento de Duque
![Duque_Ataque8](https://github.com/user-attachments/assets/8b5a49ef-543f-4be0-8dc4-647a54477feb)<br>
Resumidamente, o script controla o movimento e as ações de  Duque, que se move lateralmente em direção ao jogador, realizando a estocada para se mover e causando dano ao protagonista, pula em uma trajetória de arco após uma sequência de movimentos, lançando as bombas que causam dano no jogador ao colidir com ele. O comportamento do Duque é animado e programado.

     using UnityEngine;
     using System.Collections;

    public class DuqueMovement : MonoBehaviour
    {
    public float jumpDuration = 1f; // Tempo para completar o pulo
    public float jumpHeight = 2f; // Altura máxima da parábola
    public float dashSpeed = 5f; // A velocidade do avanço lateral
    public float actionInterval = 2f; // Intervalo entre avanços
    private Transform player;
    public float actionTimer;
    private bool isJumping = false; // Estado do pulo
    private float jumpStartTime; // Tempo de início do pulo
    private Vector2 startJumpPosition; // Ponto inicial do pulo
    private Vector2 endJumpPosition; // Ponto final do pulo
    private int advanceCount = 0; // Contador de avanços
    private const float xLimit = 5.05f; // Limite x para avanço e pulo
    private float targetPosition; // Posição alvo para o movimento

    private Animator animator;
    private SpriteRenderer spriteRenderer;
    private int ToucheHash = Animator.StringToHash("Touche");
    private int BombasHash = Animator.StringToHash("Bombas");

    void Start()
    {
        // Inicia a lógica principal após um delay de 20 segundos
        StartCoroutine(StartAfterDelay());
    }

    private IEnumerator StartAfterDelay()
    {
        Debug.Log("Aguardando 20 segundos para iniciar...");
        yield return new WaitForSeconds(20f); // Delay de 20 segundos
        Debug.Log("Iniciando lógica do Duque.");

        player = GameObject.FindGameObjectWithTag("playplay").transform; // Localiza o jogador pela tag
        actionTimer = actionInterval;
        targetPosition = transform.position.x; // Inicializa a posição alvo

        animator = GetComponent<Animator>();
        spriteRenderer = GetComponent<SpriteRenderer>();
        }

       void Update()
        {
        if (player == null) return; // Pausa a lógica se o jogador não for encontrado

        actionTimer -= Time.deltaTime;

        // Ajusta o flip para a direção do player
        spriteRenderer.flipX = player.position.x < transform.position.x;

        if (actionTimer <= 0f)
        {
            actionTimer = actionInterval;
            animator.SetBool(BombasHash, false);

            if (isJumping) return; // Pausa o avanço enquanto o pulo está acontecendo

            if (advanceCount >= 3)
            {
                StartJump(); // Inicia o pulo após 3 avanços
                advanceCount = 0; // Reseta o contador de avanços
                animator.SetBool(BombasHash, true);
                animator.SetBool(ToucheHash, false);
            }
            else
            {
                MoveTowardsPlayer(); // Executa o movimento lateral (dash)
                advanceCount++;
            }
        }

        if (actionTimer > 1)
        {
            animator.SetBool(ToucheHash, false);
        }
        else if (advanceCount <= 2)
        {
            animator.SetBool(ToucheHash, true);
            animator.SetBool(BombasHash, false);
        }

        if (isJumping)
        {
            PerformParabolicJump();
        }

        // Atualiza a posição do Duque suavemente
        transform.position = new Vector2(Mathf.Lerp(transform.position.x, targetPosition, Time.deltaTime * dashSpeed), transform.position.y);
    }

    private void MoveTowardsPlayer()
    {
        if (player == null)
        {
            Debug.LogWarning("Jogador não encontrado!");
            return;
        }

        // Calcula a posição do jogador no eixo X
        float playerX = player.position.x;

        // Determina o limite mais próximo baseado na posição do jogador
        targetPosition = playerX > transform.position.x ? xLimit : -xLimit;
    }

    private void StartJump()
    {
        isJumping = true;
        jumpStartTime = Time.time;
        startJumpPosition = transform.position;

        // Define o ponto final do pulo de acordo com o lado atual
        endJumpPosition = transform.position.x >= 0 ? new Vector2(-xLimit, transform.position.y) : new Vector2(xLimit, transform.position.y);
    }

    private void PerformParabolicJump()
    {
        float elapsedTime = Time.time - jumpStartTime;
        float progress = elapsedTime / jumpDuration;

        // Calcula a posição X entre o ponto inicial e final
        float xPosition = Mathf.Lerp(startJumpPosition.x, endJumpPosition.x, progress);

        // Calcula a altura parabólica
        float yOffset = jumpHeight * Mathf.Sin(Mathf.PI * progress);

        // Atualiza a posição com a trajetória parabólica
        transform.position = new Vector2(xPosition, startJumpPosition.y + yOffset);

        // Finaliza o pulo quando atinge o ponto final
        if (progress >= 1f)
        {
            isJumping = false;
            animator.SetBool(BombasHash, false);
        }
    }

        // Método para verificar se o Duque está pulando
        public bool IsJumping()
       {
        return isJumping;
       }

        void OnCollisionEnter2D(Collision2D collision)
        {
        // Verifica se colidiu com o player
        if (collision.gameObject.CompareTag("playplay"))
        {
            movimento1 playerScript = collision.gameObject.GetComponent<movimento1>();
            if (playerScript != null)
            {
                // Dano normal ou aumentado dependendo do dash
                float damage = advanceCount <= 2 ? 15f : 20f;
                playerScript.vida -= damage;
                Debug.Log($"Jogador atingido! Dano: {damage}");
            }
        }
        }
    }

### Pulo com Bombas
![Duque_VoandoPT3](https://github.com/user-attachments/assets/7030c665-edbd-43bb-8ee4-b3bcd076d4fb)
![BombasPT2](https://github.com/user-attachments/assets/8a3fabf7-99e8-4133-ba68-c2e3c1e3a338)<br>
O código abaixo praticamente funciona da mesma forma que os disparos de Simão na fase 4, com algumas diferenças, mostradas abaixo.

    using UnityEngine;

    public class DuqueJumpProjectile : MonoBehaviour
    {
       public GameObject projectilePrefab; // Prefab do objeto a ser instanciado
    public Transform firePoint; // Ponto de disparo dos projéteis
    public float projectileInterval = 0.5f; // Intervalo de tempo entre disparos
    private DuqueMovement duqueMovement; // Referência ao script de movimento do Duque
    private float projectileTimer;

    void Start()
    {
        duqueMovement = GetComponent<DuqueMovement>();

        if (firePoint == null)
        {
            Debug.LogWarning("Fire Point não atribuído!");
        }
        }

        void Update()
        {
        // Verifica se o Duque está pulando
        if (duqueMovement != null && duqueMovement.IsJumping())
        {
            projectileTimer -= Time.deltaTime;

            // Dispara o projétil a cada intervalo de tempo enquanto ele está pulando
            if (projectileTimer <= 0f)
            {
                LaunchProjectile();
                projectileTimer = projectileInterval;
            }
        }
       }

       private void LaunchProjectile()
       {
           if (projectilePrefab != null && firePoint != null)
           {
            Instantiate(projectilePrefab, firePoint.position, Quaternion.identity);
            Debug.Log("Projétil lançado do Duque durante o pulo.");
           }
       }
      }


