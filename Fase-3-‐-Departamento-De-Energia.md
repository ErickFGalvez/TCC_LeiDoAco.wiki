#  Departamento de Energia

## Corredor

### Corredor do Departamneto de Energia conta com diversos desafios.
![pixil-frame-0 (5)](https://github.com/user-attachments/assets/07b6f2fb-b9bb-4fdc-87da-3cdecbd4ba51)
![pixil-frame-0 (6)](https://github.com/user-attachments/assets/6672685b-ecff-4378-99d3-4429f28f51e3)

### feixes de raio 

Sao gameobjects que quando player collide ele morre reiniciando a fase

![pixil-gif-drawing (4)](https://github.com/user-attachments/assets/69dd042e-c652-4f40-8ca4-70da4edd5c7e)

Segue Script comentado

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


Como destruir o feixe de raio?
tem uma alavanca proximo ao raio que ao aperta F ele destruido.


### Lampadinhas
![pixil-gif-drawing (5)](https://github.com/user-attachments/assets/b6c5577f-1b75-4ca5-a00c-7cb9c94b62ac)
![pixil-gif-drawing (6)](https://github.com/user-attachments/assets/3af4c016-9d2f-41d5-b06c-d9607a023e71)
![pixil-gif-drawing (7)](https://github.com/user-attachments/assets/6b566d4a-2a92-4c48-860f-ed1c055c2985)

As Lampadinhas sao os Inimigos do corredor do departamento de energia, ficando estaticas ate o player se aproximar oque acaba por ativar ela fazendo ela seguir o player e quando ela morrer ativa sua segunda forma que para atacar o player.
Segue Script Comentado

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

![pixil-gif-drawing (9)](https://github.com/user-attachments/assets/0e60d3f7-240e-49aa-9081-cb6686a44163)
![pixil-gif-drawing (8)](https://github.com/user-attachments/assets/2ce191e2-fb62-4941-a72e-1b6ebfb4953a)



## Sala do Boss

