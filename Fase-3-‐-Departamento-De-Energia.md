#  Departamento de Energia

## Corredor

### Corredor do Departamento de Energia conta com diversos desafios.
![pixil-frame-0 (5)](https://github.com/user-attachments/assets/07b6f2fb-b9bb-4fdc-87da-3cdecbd4ba51)
![pixil-frame-0 (6)](https://github.com/user-attachments/assets/6672685b-ecff-4378-99d3-4429f28f51e3)

### feixes de raio 

Sao gameobjects que quando player collide ele morre reiniciando a fase

![pixil-gif-drawing (4)](https://github.com/user-attachments/assets/69dd042e-c652-4f40-8ca4-70da4edd5c7e)

Segue Script comentado

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement; // Necessário para reiniciar a cena

public class KillPlayerOnContact : MonoBehaviour
{
    // Tag do player (certifique-se de que o Player tem essa tag)
    public string playerTag = "playplay";

    // Método chamado quando algo colide com o raio (objeto com Collider2D)
    private void OnCollisionEnter2D(Collision2D collision)
    {
        // Verifica se o objeto colidido tem a tag do player
        if (collision.gameObject.CompareTag(playerTag))
        {
            RestartLevel();
        }
    }

    // Método chamado quando o player encosta no raio (para Triggers)
    private void OnTriggerEnter2D(Collider2D collision)
    {
        // Verifica se o objeto colidido tem a tag do player
        if (collision.CompareTag(playerTag))
        {
            RestartLevel();
        }
    }

    // Função para reiniciar a fase
    private void RestartLevel()
    {
        // Recarrega a cena atual
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }
}
```

Como destruir o feixe de raio?
tem uma alavanca proximo ao raio que ao aperta F ele destruido.


### Lampadinhas
![pixil-gif-drawing (5)](https://github.com/user-attachments/assets/b6c5577f-1b75-4ca5-a00c-7cb9c94b62ac)
![pixil-gif-drawing (6)](https://github.com/user-attachments/assets/3af4c016-9d2f-41d5-b06c-d9607a023e71)
![pixil-gif-drawing (7)](https://github.com/user-attachments/assets/6b566d4a-2a92-4c48-860f-ed1c055c2985)

As Lampadinhas sao os Inimigos do corredor do departamento de energia, ficando estaticas ate o player se aproximar oque acaba por ativar ela fazendo ela seguir o player e quando ela morrer ativa sua segunda forma que para atacar o player.
Segue Script Comentado

```
using UnityEngine;

public class EnemyLamparina : MonoBehaviour
{
    public Transform player;            // Referência ao transform do player
    public float detectionRange = 5f;   // Distância para o inimigo começar a seguir o player
    public float attackRange = 1.0f;    // Distância para o inimigo começar a atacar
    public float moveSpeed = 2f;        // Velocidade de movimento do inimigo
    public float damage = 10f;          // Dano causado ao player
    public float attackCooldown = 1.5f; // Tempo entre ataques
    private float nextAttackTime = 0f;  // Controle do tempo para o próximo ataque

    private Animator animator;          // Referência ao Animator do inimigo
    private bool isAttacking = false;   // Verifica se o inimigo está atacando
    private bool isFlipped = false;     // Verifica se o inimigo está virado
    private float initialYPosition;     // Variável para armazenar a posição inicial no eixo Y
    private bool isCritical = false;    // Indica se o inimigo está em estado crítico
    private float currentMoveSpeed;     // Velocidade atual do inimigo (dinâmica)

    void Start()
    {
        animator = GetComponent<Animator>();
        initialYPosition = transform.position.y; // Armazenar a posição inicial no eixo Y
        currentMoveSpeed = moveSpeed;            // Inicializar a velocidade atual
    }

    void Update()
    {
        if (isCritical)
        {
            // Se está em estado crítico, fica apenas na animação de "Cabeca"
            animator.Play("Cabeca"); // Assumindo que a animação se chama "Cabeca"
            return;
        }

        float distanceToPlayer = Vector2.Distance(transform.position, player.position);

        if (distanceToPlayer < attackRange)
        {
            // Se o inimigo está dentro da distância de ataque
            if (Time.time >= nextAttackTime && !isAttacking)
            {
                Attack();
            }
        }
        else if (distanceToPlayer < detectionRange)
        {
            // Se o inimigo está dentro da distância de detecção, mas fora da distância de ataque
            FollowPlayer();
        }
        else
        {
            // Se o player está fora da distância de detecção
            Idle();
        }

        FlipTowardsPlayer(); // Ajusta a direção do inimigo para sempre olhar em direção ao player
    }

    public void SetCriticalState()
    {
        isCritical = true;
        animator.Play("Cabeca");
    }

    public void ResetCriticalState()
    {
        isCritical = false;
        animator.Play("Idle"); // Assumindo que a animação de "parado" se chama "Idle"
    }

    void FollowPlayer()
    {
        // Definir a animação de andar
        animator.SetBool("isWalking", true);
        animator.SetBool("isAttacking", false);

        // Mover o inimigo na direção do player, mas travar o eixo Y
        Vector2 targetPosition = new Vector2(player.position.x, initialYPosition);
        transform.position = Vector2.MoveTowards(transform.position, targetPosition, currentMoveSpeed * Time.deltaTime);
    }

    void Attack()
    {
        isAttacking = true; // Define como atacando

        var playerMovement = FindAnyObjectByType<movimento1>();
        if (playerMovement != null)
        {
            playerMovement.vida -= damage;
            Debug.Log("Atacando o player!");
        }
        else
        {
            Debug.LogWarning("Player não encontrado para causar dano!");
        }

        // Definir a animação de ataque
        animator.SetBool("isWalking", false);
        animator.SetBool("isAttacking", true);

        // Definir o tempo para o próximo ataque
        nextAttackTime = Time.time + attackCooldown;

        // Adicionar efeito visual ou sonoro
        PlayAttackEffect();

        // Reiniciar o estado de ataque após o cooldown
        Invoke(nameof(ResetAttack), attackCooldown);
    }

    void ResetAttack()
    {
        isAttacking = false; // Permite que o inimigo ataque novamente
        animator.SetBool("isAttacking", false); // Atualiza a animação
    }

    void PlayAttackEffect()
    {
        Debug.Log("Efeito de ataque ativado!"); // Substitua por som ou partículas
    }

    void Idle()
    {
        // Definir a animação de idle (parado)
        animator.SetBool("isWalking", false);
        animator.SetBool("isAttacking", false);
    }

    void FlipTowardsPlayer()
    {
        float direction = player.position.x - transform.position.x;

        // Verificar se precisa virar o sprite
        if (Mathf.Sign(direction) != Mathf.Sign(transform.localScale.x))
        {
            Flip();
        }
    }

    void Flip()
    {
        // Inverte o valor da variável isFlipped
        isFlipped = !isFlipped;

        // Inverte a escala no eixo X para virar o sprite do inimigo
        Vector3 localScale = transform.localScale;
        localScale.x *= -1;
        transform.localScale = localScale;
    }

    public void ModifySpeed(float newSpeed)
    {
        currentMoveSpeed = newSpeed; // Permitir que a velocidade seja alterada dinamicamente
    }
}
```

![pixil-gif-drawing (9)](https://github.com/user-attachments/assets/0e60d3f7-240e-49aa-9081-cb6686a44163)
![pixil-gif-drawing (8)](https://github.com/user-attachments/assets/2ce191e2-fb62-4941-a72e-1b6ebfb4953a)



## Sala do Boss

![pixil-frame-0 (8)](https://github.com/user-attachments/assets/7c8330be-132c-4bf4-a502-a6ad56b7a10b)

### Boss do Departamento de Energia - Para Raio

![pixil-gif-drawing (11)](https://github.com/user-attachments/assets/f1e7b0b1-3ed9-4132-99f0-fd1d7ced9b8e)
![pixil-gif-drawing (12)](https://github.com/user-attachments/assets/5c5918dd-879e-4ee9-96a0-c775468b6516)
![pixil-gif-drawing (10)](https://github.com/user-attachments/assets/82442856-3b43-4bef-a6af-68f38309d895)

A Para Raio fica parada a fase toda mas as suas manoplas atacam o player de diversas forma, eles rodam em volta da Para Raio, Solta raios e seguem o player. a unica maneira de derrotar a Para Raio e esperar as manoplas pararem de se mexer e subir nelas para alcancar a mesma.

Segue codigo Comentado

```
using System.Collections;
using System.Collections.Generic;
using Unity.VisualScripting;
using UnityEngine;

public class VidaDoInimigo2 : MonoBehaviour
{
    public float moveSpeed = 2f; // Velocidade de movimentação horizontal
    public float moveDistance = 2f; // Distância máxima que o inimigo desce
    public float followSpeed = 3f; // Velocidade de perseguição do player
    public float followDuration = 5f; // Tempo em que o inimigo persegue o player
    private Vector3 startPosition; // Posição inicial do inimigo
    private bool isMoving = false; // Inicialmente não se move
    private GameObject player; // Referência ao GameObject do player
    private bool isMovingTowardsPlayer = false; // Flag para indicar se o inimigo está perseguindo o player
    private Vector3 playerTargetPosition; // Armazena a posição do player quando o inimigo começa a persegui-lo
    private EnemyController2 enemyController; // Referência ao script EnemyController2 para controlar o alcance de ataque

    public GameObject objectToPull; // O GameObject a ser ativado/desativado
    public bool triggerObjectPull = false; // Flag para determinar se o inimigo deve puxar o GameObject
    public float timeBeforePull = 5f; // Tempo de espera antes de ativar o GameObject
    public float pullDuration = 5f; // Tempo durante o qual o GameObject permanece ativo

    private bool isPullingObject = false; // Flag para verificar se o inimigo está no processo de ativação do GameObject

    private bool movingDown = true; // Flag para controlar a direção do movimento vertical
    private float moveDownDuration = 2f; // Tempo que leva para descer
    private float moveUpDuration = 2f; // Tempo que leva para subir
    private float moveTimer = 0f; // Timer para controlar o tempo de movimento

    private SpriteRenderer spriteRenderer; // Chama os sprites para o script
    private int PuxarHash = Animator.StringToHash("Puxar"); // Vincula com a booleana de puxar do animator
    private int AtaqueHash = Animator.StringToHash("Ataque"); // Vincula com a booleana de ataque do animator
    private int PunhoHash = Animator.StringToHash("Punho");
    private Animator animator; // Chama o animator para o script

    private void Awake()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();
        animator = GetComponent<Animator>();
    }

    void Start()
    {
        startPosition = transform.position; // Armazena a posição inicial do inimigo
        player = GameObject.FindGameObjectWithTag("playplay"); // Encontra o GameObject do player
        enemyController = GetComponent<EnemyController2>(); // Obtém o script EnemyController2

        StartCoroutine(DelayedStart()); // Inicia a coroutine que adiciona o atraso
    }

    private IEnumerator DelayedStart()
    {
        yield return new WaitForSeconds(15f); // Espera 30 segundos antes de iniciar o comportamento do inimigo

        isMoving = true; // Agora o inimigo pode começar a se mover
        StartCoroutine(StopAndResumeMovement()); // Inicia a coroutine que controla quando o inimigo para e retoma o movimento
        StartCoroutine(MoveTowardsPlayerAtIntervals()); // Inicia a coroutine que faz o inimigo perseguir o player em intervalos
    }

    void Update()
    {
        if (isMoving && !isMovingTowardsPlayer && !isPullingObject)
        {
            MoveHorizontallyAndVertical(); // Movimento horizontal e vertical
        }
        else if (isMovingTowardsPlayer && !isPullingObject)
        {
            MoveTowardsPlayer(); // Movimento em direção ao player
        }

        PreventOverlapWithOtherEnemies(); // Previne sobreposição com outros inimigos
    }

    void MoveHorizontallyAndVertical()
    {
        float newX = startPosition.x + Mathf.Sin(Time.time * moveSpeed) * moveDistance; // Movimento horizontal
        transform.position = new Vector3(newX, transform.position.y, transform.position.z);

        moveTimer += Time.deltaTime; // Atualiza o timer

        if (movingDown)
        {
            float newY = Mathf.Lerp(startPosition.y, startPosition.y - moveDistance, moveTimer / moveDownDuration);
            transform.position = new Vector3(transform.position.x, newY, transform.position.z);

            if (moveTimer >= moveDownDuration)
            {
                movingDown = false; // Muda a direção para subir
                moveTimer = 0f; // Reseta o timer
            }
        }
        else
        {
            float newY = Mathf.Lerp(startPosition.y - moveDistance, startPosition.y, moveTimer / moveUpDuration);
            transform.position = new Vector3(transform.position.x, newY, transform.position.z);

            if (moveTimer >= moveUpDuration)
            {
                movingDown = true; // Muda a direção para descer
                moveTimer = 0f; // Reseta o timer
            }
        }
    }

    void MoveTowardsPlayer()
    {
        Vector3 direction = (playerTargetPosition - transform.position).normalized;
        transform.position += direction * followSpeed * Time.deltaTime;

        if (Vector3.Distance(transform.position, playerTargetPosition) < 0.1f)
        {
            isMovingTowardsPlayer = false; // Para a perseguição
        }
    }

    IEnumerator StopAndResumeMovement()
    {
        while (true)
        {
            yield return new WaitForSeconds(30f); // Espera 30 segundos antes de parar o movimento

            isMoving = false; // Para o movimento do inimigo
            transform.position = new Vector3(transform.position.x, startPosition.y - moveDistance, transform.position.z); // Define a posição máxima

            if (enemyController != null)
            {
                enemyController.attackRange = 0; // Desativa o alcance de ataque
                animator.SetBool(PunhoHash, true);
            }

            if (triggerObjectPull && objectToPull != null && !objectToPull.activeInHierarchy)
            {
                StartCoroutine(HandlePullObject()); // Inicia a coroutine para puxar o objeto
            }

            yield return new WaitForSeconds(10f); // O inimigo fica parado por 10 segundos

            if (enemyController != null)
            {
                enemyController.attackRange = enemyController.originalAttackRange; // Restaura o alcance de ataque original
            }

            transform.position = startPosition; // Retorna à posição inicial

            yield return new WaitForSeconds(1f); // Espera 1 segundo antes de continuar o movimento

            isMoving = true; // Retoma o movimento do inimigo
            animator.SetBool(PunhoHash, false);
        }
    }

    IEnumerator MoveTowardsPlayerAtIntervals()
    {
        while (true)
        {
            yield return new WaitForSeconds(30f); // Espera 30 segundos antes de se mover em direção ao player

            if (player != null && !isPullingObject) // Se o player existir e o inimigo não estiver puxando o objeto
            {
                playerTargetPosition = player.transform.position; // Armazena a posição do player
                isMovingTowardsPlayer = true; // Começa a persegui-lo

                yield return new WaitForSeconds(followDuration); // Persegue o player por um tempo definido
                isMovingTowardsPlayer = false; // Para a perseguição
            }

            yield return new WaitForSeconds(1f); // Espera 1 segundo antes de continuar
        }
    }

    IEnumerator HandlePullObject()
    {
        isPullingObject = true; // Flag que indica que o inimigo está puxando o GameObject
        isMoving = false; // O inimigo fica estático enquanto puxa o objeto

        yield return new WaitForSeconds(timeBeforePull); // Espera um tempo antes de ativar o objeto

        objectToPull.SetActive(true); // Ativa o GameObject
        animator.SetBool(AtaqueHash, true);

        // Fixar a posição X do inimigo ao ativar o objeto
        float fixedXPosition = transform.position.x; // Guarda a posição X atual
        transform.position = new Vector3(fixedXPosition, transform.position.y, transform.position.z); // Fixar a posição X

        yield return new WaitForSeconds(pullDuration); // Espera pelo tempo que o objeto deve ficar ativo

        objectToPull.SetActive(false); // Desativa o GameObject
        isPullingObject = false; // O processo de puxar o objeto terminou
        isMoving = true; // O inimigo retoma o movimento
        animator.SetBool(AtaqueHash, false);
    }

    void PreventOverlapWithOtherEnemies()
    {
        Collider2D[] colliders = Physics2D.OverlapCircleAll(transform.position, 1.5f); // Raio de 1.5 ao redor do inimigo

        foreach (Collider2D collider in colliders)
        {
            if (collider.CompareTag("Inimigo") && collider != GetComponent<Collider2D>())
            {
                float distance = Vector2.Distance(transform.position, collider.transform.position);
                if (distance < 1f) // Define a distância mínima aceitável
                {
                    Vector2 direction = (transform.position - collider.transform.position).normalized;
                    transform.position += (Vector3)direction * (1f - distance); // Move o inimigo para longe do outro inimigo
                }
            }
        }
    }
}
```


