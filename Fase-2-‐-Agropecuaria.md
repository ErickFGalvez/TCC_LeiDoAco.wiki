## Agro Exterior 
- Será um corredor que irá direcionar o player para outra fase.

![pixil-frame-0](https://github.com/user-attachments/assets/05d1e607-f2ec-4f5c-95cf-f628343358ce)

## Agro Interior

- Será uma fase que o player terá que lutar contra alguns mercenários onde alguns o player terá que subir a escada e depois ir para a sala do Boss.

![pixil-frame-0 (3)](https://github.com/user-attachments/assets/088b55d7-e017-401c-aa90-12c3b68b5b13)

## Agro Boss

- Terá um boss e o player terá que derrota-lo para passar de fase.

![pixil-frame-0 (1)](https://github.com/user-attachments/assets/856601f9-3caf-40ea-b0db-c0eb32efe0de)

## Búfalo Bill
- O Búfalo Bill é um Boss onde sua mecânica e baseada em que ele correra e dará "chifradas" no player quando usa seu dash (Ataque).

![pixil-gif-drawing (1)](https://github.com/user-attachments/assets/c1e0a46e-4188-441f-855c-418ea6b18f10)


# Scripts

## Script da Escada
- Esse script funciona quando o player apertar a Tecla F ele ira teleportar para o Game Object que variando da posição do player ira subir ou descer. 
        
         using UnityEngine;

        public class Teleporte : MonoBehaviour
        {
            public Transform topTeleportPoint; // O ponto para teleporte no topo da escada
            public Transform bottomTeleportPoint; // O ponto para teleporte na base da escada
            private bool isNearLadder = false; // Verifica se o jogador est� perto da escada

            private void Update()
            {
                // Verifica se o jogador est� pr�ximo da escada e pressionou F
                if (isNearLadder && Input.GetKeyDown(KeyCode.F))
                {
                    GameObject player = GameObject.FindGameObjectWithTag("playplay");

                    if (player != null)
                    {
                        // Alterna entre os pontos de teleporte
                        if (Vector2.Distance(player.transform.position, bottomTeleportPoint.position) < Vector2.Distance(player.transform.position, topTeleportPoint.position))
                        {
                            player.transform.position = topTeleportPoint.position;
                        }
                        else
                        {
                            player.transform.position = bottomTeleportPoint.position;
                        }
                    }
                }
            }

            // Detecta quando o jogador entra na �rea da escada
            private void OnTriggerEnter2D(Collider2D collision)
            {
                if (collision.CompareTag("playplay"))
                {
                    isNearLadder = true;
                }
            }

            // Detecta quando o jogador sai da �rea da escada
            private void OnTriggerExit2D(Collider2D collision)
            {
                if (collision.CompareTag("playplay"))
                {
                    isNearLadder = false;
                }
            }
        }

## Script do Búfalo Bill
- este script funciona que que o boss fique andando pelo mapa porem depois de um determinado tempo ele dará um dash no player assim tirando mais da vida dele.


         using System.Collections;
        using UnityEngine;
        using UnityEngine.UI;
        using UnityEngine.SceneManagement;

        public class EnemyController : MonoBehaviour
        {
            private bool movingRight = true; // Controla a dire��o do movimento
            private Animator animator;
            private int TrotarHash = Animator.StringToHash("Trotar");
            private int DashHash = Animator.StringToHash("Trotar");

            public float speed = 4f; // Velocidade de movimento do inimigo
            public float Chifrar = 6f;
            public float attackRange = 2f;
            public float attackCooldown = 2f; // Tempo entre os ataques
            private SpriteRenderer spriteRenderer;

            private bool isChifrar;
            public float dashSpeedMultiplier = 3f; // Multiplicador de velocidade para o dash
            private bool isDashing = false;

            // Barra de vida do jogador
            public Transform player;

            // Vari�veis para controle do tempo
            private float timeSinceStart = 0f; // Tempo desde o in�cio
            private bool canMove = false;      // Controla se o inimigo pode come�ar a se mover
            public float moveDelay = 25f;      // Tempo de delay antes do inimigo se mover

            public LayerMask collisionLayers;  // Camadas que o inimigo deve considerar como colisores
            public float raycastDistance = 0.1f; // Dist�ncia do Raycast para detectar colis�es

            private float nextAttackTime = 0f;

            private void Awake()
            {
                spriteRenderer = GetComponent<SpriteRenderer>();
                animator = GetComponent<Animator>();
            }

            private void Start()
            {
                // Inicia a rotina de dash
                StartCoroutine(DashRoutine());
            }

            void Update()
            {
                float distanceToPlayer = Vector2.Distance(transform.position, player.position);
                if (distanceToPlayer <= attackRange)
                {
                    // Ataca o jogador se estiver pronto
                    if (Time.time >= nextAttackTime)
                    {
                        AttackPlayer();
                        nextAttackTime = Time.time + attackCooldown;
                    }
                    else
                    {
                        speed = 4;
                        animator.SetBool(TrotarHash, true);
                    }
                }

                // Atualiza o tempo desde o in�cio
                timeSinceStart += Time.deltaTime;

                // Ap�s o tempo de delay, o inimigo pode se mover
                if (timeSinceStart >= moveDelay)
                {
                    canMove = true;
                }

                // Apenas move o inimigo se o tempo de delay tiver passado
                if (canMove)
                {
                    MoveInDirection();
                    // Atualiza a anima��o
                    animator.SetBool(DashHash, false);
                    animator.SetBool(TrotarHash, true);
                }
            }

            void MoveInDirection()
            {
                // Verifica se h� um obst�culo � frente usando Raycast
                if (IsObstacleAhead())
                {
                    // Se colidir com algo, inverte a dire��o
                    movingRight = !movingRight;
                }

                // Movimenta o inimigo para a direita ou esquerda com base na dire��o atual
                float moveDirection = movingRight ? 1 : -1;
                transform.Translate(Vector2.right * moveDirection * speed * Time.deltaTime);

                // Flipar o inimigo baseado na dire��o do movimento
                if (movingRight)
                {
                    transform.localScale = new Vector3(1, 1, 1);
                }
                else
                {
                    transform.localScale = new Vector3(-1, 1, 1);
                }
            }

            // Verifica se h� um obst�culo � frente usando Raycast
            bool IsObstacleAhead()
            {
                // Determina a dire��o do Raycast
                Vector2 direction = movingRight ? Vector2.right : Vector2.left;

                // Faz o Raycast e verifica se colide com algo
                RaycastHit2D hit = Physics2D.Raycast(transform.position, direction, raycastDistance, collisionLayers);

                // Desenha o Raycast no editor para visualiza��o
                Debug.DrawRay(transform.position, direction * raycastDistance, Color.red);

                // Retorna true se houver uma colis�o
                return hit.collider != null;
            }

            private void OnDrawGizmosSelected()
            {
                Gizmos.color = Color.red;
                Gizmos.DrawWireSphere(transform.position, attackRange); // Alcance do ataque � um exemplo
            }

            void AttackPlayer()
            {
                float damage = isDashing ? 40f : 20f; // Aumenta o dano durante o dash
                FindAnyObjectByType<movimento1>().vida -= damage;

                animator.SetBool(DashHash, true);
                animator.SetBool(TrotarHash, false);
                speed = Chifrar;

                Debug.Log("Atingido com " + damage + " de dano!");
            }

            private IEnumerator DashRoutine()
            {
                while (true)
                {
                    // Define intervalo aleat�rio entre 5 e 7 segundos para o pr�ximo dash
                    float dashInterval = Random.Range(5f, 7f);
                    yield return new WaitForSeconds(dashInterval);

                    StartDash();
                    yield return new WaitForSeconds(1f); // Dura��o do dash (ajuste conforme necess�rio)
                    EndDash();
                }
            }

            private void StartDash()
            {
                if (!isDashing)
                {
                    speed *= dashSpeedMultiplier;
                    isDashing = true;
                }
            }

            private void EndDash()
            {
                speed /= dashSpeedMultiplier;
                isDashing = false;
            }

            void OnCollisionEnter2D(Collision2D collision)
            {
                // Verifica se colidiu com o player
                if (collision.gameObject.CompareTag("playplay"))
                {
                    movimento1 playerScript = collision.gameObject.GetComponent<movimento1>();
                    if (playerScript != null)
                    {
                        float damage = isDashing ? 40f : 10f; // Aumenta o dano durante o dash
                        playerScript.vida -= damage;
                        Debug.Log("Jogador atingido com " + damage + " de dano!");
                    }
                }

## Script da Vida do Boss

- Este script serve para ter um controle de vida no Boss fazendo que eles tenham uma vida máxima juntamente com um controle visual através da barra de vida .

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


            }
        }
## Troca de Arma
- Ao derrotar o Boss ele dropar a arma através deste código e depois de coletar com a tecla F ele te mandara para outra fase.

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
