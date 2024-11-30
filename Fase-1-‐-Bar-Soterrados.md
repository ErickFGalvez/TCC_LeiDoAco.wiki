## Bar Soterrados
![Bar](https://github.com/user-attachments/assets/269528b9-853c-4333-9971-97835caa3322)


### Mercenários

- serão inimigos que iram atacar o protagonista até o protagonista derrota-los ou perder.

![pixil-gif-drawing (2)](https://github.com/user-attachments/assets/bc205953-3ec8-42c2-9a6a-0f1b8a1ba4e1)

### Dylan Kelly(Barman)

- será um NPC interativo onde ele conversará com o protagonista e o guiará.

![image](https://github.com/user-attachments/assets/c06ad768-9dbb-480a-8060-429b962ce516)

## Scripts


### Scripts dos Mercenários 
 - Este script esta comentado mas ele funciona da seguinte maneira ao localizar o game object de referencia (o Player) ele ira prossegui-lo e começará a dar dano nele. 

         using System.Collections;
         using UnityEngine;
         using UnityEngine.UI;
         using UnityEngine.SceneManagement; // Necess�rio para recarregar a cena

          public class EnemyControlMerce : MonoBehaviour
              {
        private Rigidbody2D rb;
        private float horizontalInput;

        public Transform player;       // Refer�ncia ao jogador
        public float speed = 2f;       // Velocidade de movimento do inimigo
        public float attackRange = 1.5f; // Dist�ncia para come�ar a atacar o jogador
        public float damage = 10f;     // Quantidade de dano a ser aplicada ao jogador
        public float attackCooldown = 2f; // Tempo entre os ataques
        private SpriteRenderer spriteRenderer;

        private float nextAttackTime = 0f;

        // Barra de vida do jogador
        

        private void Awake()
        {
            rb = GetComponent<Rigidbody2D>();
            spriteRenderer = GetComponent<SpriteRenderer>();

        }

        

        void Update()
        {
            horizontalInput = Input.GetAxis("Horizontal");

            // Dist�ncia entre o inimigo e o jogador
            float distanceToPlayer = Vector2.Distance(transform.position, player.position);

            // Se a dist�ncia for maior que a faixa de ataque, persegue o jogador
            if (distanceToPlayer > attackRange)
            {
                ChasePlayer();
            }
            else if (distanceToPlayer <= attackRange) // Verifica se o jogador est� na faixa de ataque
            {
                // O inimigo est� dentro da faixa de ataque e pode atacar
                if (Time.time >= nextAttackTime)
                {
                    AttackPlayer();
                    nextAttackTime = Time.time + attackCooldown;
                }
            }
        }

        void ChasePlayer()
        {
            // Move o inimigo apenas no eixo X (esquerda e direita)
            Vector2 direction = (player.position - transform.position).normalized;

            // Mantemos a posi��o Y atual do inimigo, permitindo apenas movimento no eixo X
            Vector2 targetPosition = new Vector2(player.position.x, transform.position.y);

            // Move o inimigo na dire��o do jogador, apenas no eixo X
            transform.position = Vector2.MoveTowards(transform.position, targetPosition, speed * Time.deltaTime);

            // Flipar o inimigo baseado na dire��o do movimento
            if (direction.x > 0)
            {
                // Se o jogador est� � direita, flipar para a direita
                transform.localScale = new Vector3(1, 1, 1);
            }
            else if (direction.x < 0)
            {
                // Se o jogador est� � esquerda, flipar para a esquerda
                transform.localScale = new Vector3(-1, 1, 1);
            }
        }

        void AttackPlayer()
        {
            FindAnyObjectByType<movimento1>().vida -= damage;
            // Aplica dano ao jogador e atualiza a barra de vida
            Debug.Log("Acertado");
        }



        // Para testes no editor, desenha o alcance de ataque do inimigo
        private void OnDrawGizmosSelected()
        {
            Gizmos.color = Color.red;
            Gizmos.DrawWireSphere(transform.position, attackRange);
            }
        }

## Vida do Mercenarios
- Este script serve para ter um controle de vida nos inimigos fazendo que eles tenham uma vida maxima.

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



### Scripts do Barman 
- Este script esta comentado mas ele funciona da seguinte Maneira através de um canvas ele digitara tudo que foi escrito o que ele dirá porem esse script também vem com a função de quando o dialogo acabar ele mudará de cena .

           using System.Collections;
           using System.Collections.Generic;
           using UnityEngine;
           using UnityEngine.UI;
           using UnityEngine.SceneManagement; // Necess�rio para carregar novas cenas

           public class DialogoBarmem : MonoBehaviour
           {
        public string[] dialogueNpc; // Guarda os di�logos do NPC em uma matriz
        public int dialogueIndex; // �ndice de um di�logo espec�fico do NPC

        public GameObject dialoguePanel; // Acesso ao painel de di�logo
        public GameObject Tutorial;
        public Text dialogueText; // Acesso ao texto do painel de di�logo

        public Text nameNpc; // Acesso ao texto do nome do NPC
        public Image imageNpc; // Acesso � imagem do NPC
        public Sprite spriteNpc; // Acesso aos sprites da imagem

        public List<GameObject> objectsToDestroy; // Lista de objetos a serem destru�dos

        public Canvas faseCanvas; // Refer�ncia ao Canvas da fase
        public string nextSceneName; // Nome da pr�xima cena a ser carregada (definida no Inspector)

        private movimento1 playerMovement; // Refer�ncia ao script movimento1
        private bool startDialogue; // Indica se o di�logo j� come�ou

        // Start � chamado antes do primeiro frame
        void Start()
        {
            dialoguePanel.SetActive(false);
            Tutorial.SetActive(false);

            // Obt�m a refer�ncia ao script movimento1 usando o m�todo atualizado FindFirstObjectByType
            playerMovement = Object.FindFirstObjectByType<movimento1>();
        }

        // Update � chamado uma vez por frame
        void Update()
        {
            // Verifica se todos os objetos foram destru�dos
            CheckObjectsDestroyed();
        }

        // Verifica se todos os objetos foram destru�dos
        void CheckObjectsDestroyed()
        {
            // Remove qualquer objeto que tenha sido destru�do da lista
            objectsToDestroy.RemoveAll(obj => obj == null);

            // Se todos os objetos foram destru�dos e o di�logo ainda n�o come�ou
            if (objectsToDestroy.Count == 0 && !startDialogue)
            {
                StartDialogue(); // Inicia o di�logo
            }
        }

        void NextDialogue()
        {
            dialogueIndex++;

            if (dialogueIndex < dialogueNpc.Length)
            {
                StartCoroutine(ShowDialogue());
            }
            else
            {
                dialoguePanel.SetActive(false);
                startDialogue = false;
                dialogueIndex = 0;

                // Fecha o Canvas da fase quando o di�logo termina
                faseCanvas.gameObject.SetActive(false);
                Tutorial.SetActive(false);

                // Inicia a corotina para trocar de fase ap�s 3 segundos
                StartCoroutine(ChangeSceneAfterDelay(3f));
            }
        }

        void StartDialogue()
        {
            nameNpc.text = "Dylan Kelly"; // Define o nome do NPC
            imageNpc.sprite = spriteNpc; // Define a imagem do NPC
            startDialogue = true; // Marca que o di�logo come�ou
            dialogueIndex = 0; // Reinicia o �ndice do di�logo
            dialoguePanel.SetActive(true); // Ativa o painel de di�logo
            Tutorial.SetActive(true );
            StartCoroutine(ShowDialogue()); // Inicia a corotina para mostrar o di�logo

            // Zera a velocidade do player, impedindo-o de se mover
            playerMovement.velocidade = 0;
        }

        IEnumerator ShowDialogue()
        {
            dialogueText.text = ""; // Reseta o texto do di�logo
            foreach (char letter in dialogueNpc[dialogueIndex]) // Para cada letra no di�logo
            {
                dialogueText.text += letter; // Adiciona a letra ao texto
                yield return new WaitForSeconds(0.05f); // Espera um pouco antes de adicionar a pr�xima letra
            }

            // Chama NextDialogue ap�s a exibi��o do di�logo
            yield return new WaitUntil(() => Input.GetKeyDown(KeyCode.F)); // Espera o jogador pressionar a tecla "F" para avan�ar
            NextDialogue();
        }

        // Corotina para trocar de cena ap�s 3 segundos
        IEnumerator ChangeSceneAfterDelay(float delay)
        {
            yield return new WaitForSeconds(delay);

            // Carrega a pr�xima cena definida no Inspector
            if (!string.IsNullOrEmpty(nextSceneName))
            {
                SceneManager.LoadScene(nextSceneName);
            }
            else
            {
                Debug.LogWarning("Nenhuma cena foi definida para ser carregada.");
            }
        }
        }

## Script de Movimentação 
- O Script já comentado funciona tem referencia um game Object para saber se ele esta pisando em algo e a layer chão para saber se ele esta pisando no chão justamente com as animações que funcionam com animaitor's booleanos controlados pelo script.

        using System.Collections;
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.SceneManagement;

        public class movimento1 : MonoBehaviour
        {
            private float horizontalInput;
            private Rigidbody2D rb;

            [SerializeField] public int velocidade = 5;
            [SerializeField] private Transform peDoPersonagem;
            [SerializeField] private LayerMask chaoLayer;

            public bool estaNoChao;
            private Animator animator;
            private SpriteRenderer spriteRenderer;
            private int andarHash = Animator.StringToHash("andar");
            private int pularHash = Animator.StringToHash("pular");
            private int dashHash = Animator.StringToHash("dash");

            private bool isDashing;
            public float duracaoDash = 0.2f; // Duração do dash
            public float dashSpeed = 15f; // Velocidade do dash
            private float originalVelocityX;
            private bool canDash = true;
            private bool isAttacking = false; // Controle do estado de ataque

            public BarraVida barra;
            public float vida = 100f;

            public GameObject TelaMorte;

            private void Awake()
            {
                rb = GetComponent<Rigidbody2D>();
                animator = GetComponent<Animator>();
                spriteRenderer = GetComponent<SpriteRenderer>();
            }

            void Start()
            {
                    TelaMorte.SetActive(false);
            }

            void Update()
            {
                // Bloqueia o movimento se o personagem estiver atacando
                if (isAttacking) return;

                horizontalInput = Input.GetAxis("Horizontal");

                // Apenas atualizar a animação de andar se não estiver em dash
                if (!isDashing)
                {
                    animator.SetBool(andarHash, horizontalInput != 0); // Controla a animação de correr
                }

                if (Input.GetKeyDown(KeyCode.Space) && estaNoChao)
                {
                    rb.AddForce(Vector2.up * 3500);
                }

                estaNoChao = Physics2D.OverlapCircle(peDoPersonagem.position, 0.2f, chaoLayer);
                animator.SetBool(pularHash, !estaNoChao);

                if (horizontalInput > 0)
                {
                    spriteRenderer.flipX = false;
                }
                else if (horizontalInput < 0)
                {
                    spriteRenderer.flipX = true;
                }

                if (Input.GetKeyDown(KeyCode.LeftShift) && canDash)
                {
                    StartCoroutine(Dash());
                    animator.SetBool(dashHash, true); // Inicia a animação de dash
                }
                else
                {
                    animator.SetBool("dash", false);
                }

                barra.AlterarVida(vida);

                if (vida <= 0)
                {
                    Debug.Log("Jogador morreu!");
                    StartCoroutine(RestartLevelAfterDelay(30f)); // Chama o método para reiniciar a fase após 2 segundos
                    TelaMorte.SetActive(true);
                }
            }

            private void FixedUpdate()
            {
                // Bloqueia o movimento se o personagem estiver atacando
                if (isAttacking || isDashing) return;

                rb.velocity = new Vector2(horizontalInput * velocidade, rb.velocity.y);
            }

            public void StartAttack()
            {
                if (!isAttacking)
                {
                    StartCoroutine(Attack());
                }
            }

            private IEnumerator Attack()
            {
                isAttacking = true;
                animator.SetBool("Atacando", true); // Inicia a animação de ataque

                // Aguarda o tempo de duração da animação de ataque
                yield return new WaitForSeconds(animator.GetCurrentAnimatorStateInfo(0).length);

                animator.SetBool("Atacando", false); // Volta para o estado padrão
                isAttacking = false;
            }

            private IEnumerator Dash()
            {
                canDash = false;
                isDashing = true;

                // Salva a velocidade original
                originalVelocityX = rb.velocity.x;

                // Define a nova velocidade do dash
                rb.velocity = new Vector2(originalVelocityX > 0 ? dashSpeed : -dashSpeed, rb.velocity.y);

                yield return new WaitForSeconds(duracaoDash);

                // Restaura a velocidade original após o dash
                rb.velocity = new Vector2(originalVelocityX, rb.velocity.y);
                isDashing = false;

                // Retorna para a animação de correr, mesmo se o dash terminar
                animator.SetBool(andarHash, horizontalInput != 0);

                // Permite o próximo dash após um pequeno tempo
                yield return new WaitForSeconds(2f); // Tempo de recarga do dash
                canDash = true;
            }
            IEnumerator RestartLevelAfterDelay(float delay)
            {
                yield return new WaitForSeconds(delay);
                SceneManager.LoadScene(SceneManager.GetActiveScene().name); // Recarrega a cena atual
            }
        }


## Script da Arma
- Este script estará presente no projeto todo tendo algumas variações pequenas porem ele está todo comentado. 

                   using System.Collections;
                   using System.Collections.Generic;
                   using UnityEngine;
                   using UnityEngine.UI;
  
                  public class matadora : MonoBehaviour 
                   {
                public float attackRange = 2.0f;  // Alcance do ataque corpo a corpo
                public int damage = 10;  // Dano causado pelo ataque
                public float attackCooldown = 1.0f;  // Tempo de espera entre ataques
                public Transform attackPoint;  // Ponto de origem do ataque
                public LayerMask enemyLayers;  // Camadas de objetos que podem receber dano (ex: "Inimigo")
                public GameObject Tutorial;

                public Canvas Canvas; // Acesso ao Canvas
                private SpriteRenderer spriteRenderer; // Acesso aos sprites de armas
                public Image imageGun; // Acesso à imagem da arma
                public Sprite spriteGun; // Acesso ao sprite da arma
                public Text Currentammo; // Munição atual

                public int Municao = 12;
                public bool Recarga = false;
                public bool RecargaCooldown = false;
                public double RecargaTimer = 0f;

                public bool Atacando = false;

                public AudioSource attackSound;  // Efeito sonoro de ataque

                private Animator animator;  // Referência ao componente Animator
                private bool canAttack = true;  // Indica se o personagem pode atacar

                void Start()
                {
                    animator = GetComponent<Animator>();
                    animator.SetBool("Atacando", false);  // Garante que o personagem comece com a animação de "respirando"
                    imageGun.sprite = spriteGun;
                    Tutorial.SetActive(false);

                    // Inicializa o som de ataque se o AudioSource estiver atribuído
                    if (attackSound != null)
                    {
                        attackSound.Stop();  // Garante que o som não toque imediatamente
                    }
                }

                void Update()
                {
                    if (Input.GetMouseButtonDown(0) && canAttack)  // Ativar ataque quando o botão esquerdo do mouse for clicado
                    {
                        StartCoroutine(Attack());
                        Tutorial.SetActive(false);
                    }
                    else
                    {
                        FindAnyObjectByType<movimento1>().velocidade = 5;
                    }

                    Currentammo.text = Municao.ToString() + "/12";

                    if (Municao <= 0)
                    {
                        canAttack = false;
                    }

                    if (Input.GetKeyDown(KeyCode.R) && Recarga == true)
                    {
                        Recarga = false;
                        RecargaCooldown = true;
                    }

                    if (RecargaCooldown == true)
                    {
                        RecargaTimer += 1 * Time.deltaTime;

                        if (RecargaTimer >= 3)
                        {
                            RecargaCooldown = false;
                            RecargaTimer = 0;
                            Municao = 12;
                            canAttack = true;
                        }
                    }

                    if (Atacando == true)
                    {
                        FindAnyObjectByType<movimento1>().velocidade = 0;
                        FindAnyObjectByType<movimento1>().dashSpeed = 0;
                        FindAnyObjectByType<movimento1>().estaNoChao = false;
                    }
                    else
                    {
                        FindAnyObjectByType<movimento1>().velocidade = 5;
                        FindAnyObjectByType<movimento1>().dashSpeed = 15;
                    }
                }

                IEnumerator Attack()
                {
                    canAttack = false;
                    animator.SetBool("Atacando", true);
                    Atacando = true;

                    // Inicia o efeito sonoro de ataque
                    if (attackSound != null && !attackSound.isPlaying)
                    {
                        attackSound.Play();
                    }

                    Collider2D[] hitEnemies = Physics2D.OverlapCircleAll(attackPoint.position, attackRange, enemyLayers);

                    Debug.Log("Inimigos atingidos: " + hitEnemies.Length);  // Para verificar se inimigos estão sendo atingidos
                    FindAnyObjectByType<movimento1>().velocidade = 0;
                    Municao -= 1;

                    if (hitEnemies.Length > 0)
                    {
                        foreach (Collider2D enemy in hitEnemies)
                        {
                            if (enemy.CompareTag("enemy"))
                            {
                                // Verifica se o inimigo tem VidaDoBoss
                                VidaDoBoss vidaDoBoss = enemy.GetComponent<VidaDoBoss>();
                                if (vidaDoBoss != null)
                                {
                                    vidaDoBoss.TakeDamage(damage);
                                    Debug.Log("Dano aplicado ao inimigo com VidaDoBoss: " + damage);
                                }
                                else
                                {
                                    Debug.LogError("Nenhum componente VidaDoBoss encontrado no inimigo: " + enemy.name);
                                }
                            }
                        }
                
                    }

                    yield return new WaitForSeconds(animator.GetCurrentAnimatorStateInfo(0).length);
                    // Para o efeito sonoro de ataque
                    if (attackSound != null && attackSound.isPlaying)
                    {
                        attackSound.Stop();
                    }

                    animator.SetBool("Atacando", false);
                    Atacando = false;
                    yield return new WaitForSeconds(attackCooldown);
                    canAttack = true;

                
                }

                // Função para desenhar o raio de alcance no editor
                void OnDrawGizmosSelected()
                {
                    if (attackPoint == null)
                        return;

                    Gizmos.DrawWireSphere(attackPoint.position, attackRange);
                }
            }
