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

