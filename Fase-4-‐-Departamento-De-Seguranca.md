# Departamento De Seguranca
## Corredor do Departamento de Seguranca

O corredor tem 3 Segurancas que atiram no player sempre que ele se aproxima.

![pixil-frame-0 (9)](https://github.com/user-attachments/assets/4a6f31fa-1ff7-4684-b95e-95c83e14ba96)

![pixil-gif-drawing (13)](https://github.com/user-attachments/assets/e0124f34-d4c8-401d-9178-8a0cf07b5d0c)

### Segurancas

O script olha a bala e o script que define o ataque dos segurancas. Segue Script Comentado

```

using System.Collections;
using UnityEngine;

public class OlhaABala : MonoBehaviour
{
    public Transform player;                // Referência ao jogador
    public GameObject projectilePrefab;     // Prefab do projétil que será disparado
    public float shootingRange = 10f;       // Distância para o inimigo começar a atirar
    public float fireRate = 2.7f;           // Intervalo de tempo entre cada tiro
    public Transform firePoint;             // Ponto de onde o projétil é disparado
    private float nextFireTime;             // Tempo para o próximo tiro
    private Animator animator;              // Controlador de animação
    private bool isFlipped = false;         // Verifica se o inimigo está virado

    private void Start()
    {
        animator = GetComponent<Animator>();
        nextFireTime = 0f;
    }

    private void Update()
    {
        float distanceToPlayer = Vector2.Distance(transform.position, player.position);

        // Verifica se o jogador está dentro do alcance de tiro
        if (distanceToPlayer <= shootingRange)
        {
            // Ativa a animação de ataque
            animator.SetBool("isAttacking", true);

            // Verifica se é hora de atirar
            if (Time.time >= nextFireTime)
            {
                Shoot();
                nextFireTime = Time.time + fireRate;
            }
        }
        else
        {
            // Retorna para a animação de Idle
            animator.SetBool("isAttacking", false);
        }

        // Ajusta a direção do inimigo para sempre olhar em direção ao player
        FlipTowardsPlayer();
    }

    private void FlipTowardsPlayer()
    {
        // Verifica se o player está à esquerda ou direita do inimigo e ajusta a orientação
        if (player.position.x < transform.position.x && !isFlipped)
        {
            Flip();
        }
        else if (player.position.x > transform.position.x && isFlipped)
        {
            Flip();
        }
    }

    private void Flip()
    {
        // Inverte o valor da variável isFlipped
        isFlipped = !isFlipped;

        // Inverte a escala no eixo X para virar o sprite do inimigo
        Vector3 localScale = transform.localScale;
        localScale.x *= -1;
        transform.localScale = localScale;
    }

    private void Shoot()
    {
        // Instancia o projétil no ponto de disparo
        GameObject projectile = Instantiate(projectilePrefab, firePoint.position, Quaternion.identity);

        // Calcula a direção inicial em que o projétil deve ir
        Vector2 direction = (player.position - firePoint.position).normalized;

        // Configura a direção no script Bala
        Bala balaScript = projectile.GetComponent<Bala>();
        if (balaScript != null)
        {
            balaScript.SetDirection(direction);
        }
    }
}
```
Script Bala e o que define o comportamento da bala.
Segue script comentado


```
using UnityEngine;

public class Bala : MonoBehaviour
{
    public float speed = 20f;      // Velocidade do projétil
    private Vector2 direction;    // Direção do projétil

    // Define a direção do projétil
    public void SetDirection(Vector2 newDirection)
    {
        direction = newDirection.normalized; // Normaliza a direção para evitar velocidades inconsistentes
    }

    private void Update()
    {
        // Move o projétil continuamente na direção definida
        transform.Translate(direction * speed * Time.deltaTime, Space.World);
    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        // Verifica se o projétil colidiu com o jogador
        if (collision.CompareTag("playplay"))
        {
            // Exibe um alerta no console
            Debug.Log("O jogador foi atingido!");

            // Aqui você pode adicionar outros efeitos, como reduzir a vida do jogador
            FindAnyObjectByType<movimento1>().vida -= 5f;

            // Destrói o projétil após o impacto
            Destroy(gameObject);
        }
    }

    private void OnBecameInvisible()
    {
        // Destroi o projétil quando ele sai da tela
        Destroy(gameObject);
    }
}
```
O Script vida do inimigo define a vida dos segurancas

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class VidaDoInimigo : MonoBehaviour
{
    public int maxHealth = 100;
    public int currentHealth;

    void Start()
    {
        currentHealth = maxHealth;  // Define a sa�de inicial como a m�xima
    }

    public void TakeDamage(int damage)
    {
        currentHealth -= damage;

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
       
        Destroy(gameObject);  // Destroi o inimigo
    }
}
```

## Sala Do Boss

### Bosses Do Departamento De Seguranca - Joao E Simao

![pixil-gif-drawing (14)](https://github.com/user-attachments/assets/fce1f028-5aba-4a94-85dc-48d3d295fb4d)

![pixil-gif-drawing (15)](https://github.com/user-attachments/assets/c0f9f649-622b-4b70-86a4-dc29ccf27c72)

Joao e Simao sao um casal que sao os chefes da seguranca, sendo Joao um capoeirista focado no ataque corpo a corpo enquanto Simao e mais focado em ataques a distancia.
Segue script do Joao comentado.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class EnemyChasePlayer : MonoBehaviour
{
    public float moveSpeed = 2f;                // Velocidade base de movimento
    public float moveDistanceMultiplier = 3f;  // Multiplicador da distância movida
    public float delayBeforeChase = 25f;       // Delay antes de começar a perseguir
    private Transform player;                  // Referência ao jogador

    void Start()
    {
        // Encontrar o jogador pela tag 'playplay'
        player = GameObject.FindGameObjectWithTag("playplay").transform;

        // Inicia a perseguição com delay
        StartCoroutine(DelayedChase());
    }

    IEnumerator DelayedChase()
    {
        // Espera pelo tempo do delay
        yield return new WaitForSeconds(delayBeforeChase);

        // Inicia o movimento repetido após o delay
        InvokeRepeating("MoveTowardsPlayer", 0f, 2f); // Intervalo fixo de 2 segundos
    }

    void MoveTowardsPlayer()
    {
        if (player != null)
        {
            // Mantém a posição Y do inimigo constante e move apenas no eixo X
            Vector2 targetPosition = new Vector2(player.position.x, transform.position.y);

            // Calcula a distância para mover com base no multiplicador e moveSpeed
            float step = moveSpeed * moveDistanceMultiplier * Time.deltaTime;

            // Move suavemente o inimigo em direção ao player apenas no eixo X
            transform.position = Vector2.MoveTowards(transform.position, targetPosition, step);
        }
    }

    void OnCollisionEnter2D(Collision2D collision)
    {
        // Verifica se colidiu com o player
        if (collision.gameObject.CompareTag("playplay"))
        {
            movimento1 playerScript = collision.gameObject.GetComponent<movimento1>();
            if (playerScript != null)
            {
                playerScript.vida -= 10f;
            }
        }
    }
}
```
Apos a morte do Joao Simao aumenta a velocidade dos seus disparos ficando mais velozes.
Segue scripts do Simao comentado.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class EnemyShooter : MonoBehaviour
{
    public GameObject projectilePrefab;  // Prefab do GameObject que será atirado
    public Transform shootPoint;         // Ponto de onde o GameObject será atirado
    public float shootForce = 5f;        // Força com que o GameObject será atirado
    public float initialShootInterval = 4f; // Intervalo de tempo entre os disparos (inicialmente 4 segundos)
    public float reducedShootInterval = 2f; // Intervalo após a destruição do GameObject
    public GameObject targetToDestroy;   // GameObject que, ao ser destruído, altera o intervalo
    public float delayBeforeShooting = 25f; // Tempo de atraso antes de iniciar os disparos
    private Transform player;
    private float currentShootInterval;  // Intervalo atual de disparo

    void Start()
    {
        // Encontrar o player pela tag
        player = GameObject.FindGameObjectWithTag("playplay").transform;

        currentShootInterval = initialShootInterval; // Inicializa o intervalo de disparo

        // Inicia a Coroutine para esperar o delay antes de começar a disparar
        StartCoroutine(StartShootingAfterDelay());
    }

    IEnumerator StartShootingAfterDelay()
    {
        // Espera o tempo de delay configurado
        yield return new WaitForSeconds(delayBeforeShooting);

        // Inicia o disparo repetido após o delay
        InvokeRepeating("Shoot", 0f, currentShootInterval);
    }

    void Update()
    {
        // Verifica se o GameObject que irá causar a mudança foi destruído
        if (targetToDestroy == null)
        {
            // Se ainda não foi alterado, muda o intervalo de disparo para 2 segundos
            if (currentShootInterval != reducedShootInterval)
            {
                currentShootInterval = reducedShootInterval;
                CancelInvoke("Shoot"); // Cancela os disparos anteriores
                InvokeRepeating("Shoot", 0f, currentShootInterval); // Inicia os disparos com novo intervalo
            }
        }
    }

    void Shoot()
    {
        if (player != null)
        {
            // Cria o GameObject no ponto de tiro
            GameObject projectile = Instantiate(projectilePrefab, shootPoint.position, Quaternion.identity);

            // Calcula a direção para atirar o objeto
            Vector2 shootDirection = (player.position - shootPoint.position).normalized;

            // Adiciona força ao GameObject para ir em direção ao player
            Rigidbody2D rb = projectile.GetComponent<Rigidbody2D>();
            if (rb != null)
            {
                rb.velocity = shootDirection * shootForce; // Define a velocidade para o projetil
            }
        }
    }
}
```

Essa fase como tem 2 bosses apos a morte do Joao aparece escadas para o player subir para a area do Simao.
Segue Scrit comentado.

```
using UnityEngine;

public class ActivateOnDestroy : MonoBehaviour
{
    // Referência para o GameObject que será destruído
    public GameObject targetToDestroy;

    // Referências para os GameObjects a serem ativados
    public GameObject object1;
    public GameObject object2;

    private void Update()
    {
        // Verifica se o GameObject que será destruído foi destruído
        if (targetToDestroy == null)
        {
            ActivateObjects();
            Destroy(gameObject); // Destrói este objeto (ou pode ser removido se não for necessário)
            FindAnyObjectByType<DialogoJoao>().startDialogue = true;
        }
    }

    private void ActivateObjects()
    {
        if (object1 != null) object1.SetActive(true);
        if (object2 != null) object2.SetActive(true);
    }
}
```

Segue Script de vida dos Bosses comentado.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;  // Necessário para usar o Slider

public class VidaDoBoss : MonoBehaviour
{
    public int maxHealth = 100;
    public int currentHealth;
    public Slider healthSlider;  // Slider que representa a barra de vida

    void Start()
    {
        currentHealth = maxHealth;  // Define a saúde inicial como a máxima
        healthSlider.maxValue = maxHealth;  // Define o valor máximo do slider como a saúde máxima
        healthSlider.value = currentHealth; // Inicia o slider com a saúde total
    }

    public void TakeDamage(int damage)
    {
        currentHealth -= damage;
        healthSlider.value = currentHealth; // Atualiza o valor do slider para a saúde atual

        if (currentHealth <= 0)
        {
            Die();
        }
    }

    void Die()
    {
        Destroy(gameObject);  // Destroi o inimigo
    }
}
```
