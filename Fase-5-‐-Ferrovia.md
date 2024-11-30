# Design
Esta fase diferente de algumas outras é dividida em três partes, sendo elas:
1. Restaurante(Mordomos)
2. Ferrovia Bar
3. Cabine(Sala do Chefão Gaius)

## Restaurante
Nesta primeira parte o protagonista lida com os mordomos robôs, que ataca tudo que estiver perto. O script para a movimentação e ataque baseados na "IA" básica do Unity são os mesmos utilizados das "Lampadinhas" na Fase 3. Ao chegar no final ele transita para a próxima cena(O método utilizado também e o mesmo quando a troca de cena foi apresentada na Fase 1).<br>
### Mapa da Cena
![restaurante1](https://github.com/user-attachments/assets/cff80a5f-1161-4a6a-b9c5-64e79e07d4fb)<br>
### Capanga: Mordomo
![mordomoparado](https://github.com/user-attachments/assets/1d57183e-683f-4108-a6bb-1fe33d94fafa)<br>
Assim como o Script para movimentação e o mesmo, o controlador de animação dos mordomos também e atrelado ao código da mesma forma, exceto que as animações iniciadas são diferentes(Já que as animações tocadas são a do mordomo).

## Ferrovia Bar
Na segunda parte, ela serve como uma transição da parte 1 para a parte do Chefão. Ela simula o bar assim  como a primeira fase, no entanto aqui não tem ninguém para conversar. O único item visível e uma caixa de munição. 
### Bar
![bar2](https://github.com/user-attachments/assets/896ebbf5-676c-4a2a-8aed-085d1fe4fdd0)
### Caixa de Munição
![pixil-frame-0 (4)](https://github.com/user-attachments/assets/b698d0b7-d44f-4448-9392-12d26d2ca98c)
### Script da Caixa de Munição
A forma que esse código funciona e que, quando o personagem se aproxima de uma das caixas de munições ele consegue coletar ela pressionando "F". Isso e feito com uma variável atrelada a posição do personagem sendo comparada com a posição ate a caixa. Ao pressionar "F", o código busca a variável "Recarga" dos scripts das armas, permitindo o jogador recarregar a arma. 

     using System.Collections;
     using System.Collections.Generic;
     using Unity.VisualScripting;
     using UnityEngine;

       public class CaixaAmmo : MonoBehaviour
        {
         public GameObject objectToDestroy;
         private Transform player;
         public float activationDistance = 2f;
         public GameObject Tutorial;

         private void Start()
         {
        // Encontra o jogador pelo tag "Player" e faz uma verificação
        GameObject playerObject = GameObject.FindGameObjectWithTag("playplay");
        Tutorial.SetActive(false);

        if (playerObject != null)
        {
            player = playerObject.transform;
        }
        else
        {
            Debug.LogError("Jogador não encontrado! Certifique-se de que o jogador tem a tag 'Player'.");
        }
       }
 
       private void Update()
        {
        // Só prosseguir se o player estiver definido
        if (player == null) return;

        // Calcula a distância entre o jogador e a alavanca em 2D
        float distance = Vector2.Distance(player.position, transform.position);

        if (distance <= activationDistance)
        {
            Tutorial.SetActive(true);
        }

        // Se a tecla F for pressionada e o jogador estiver dentro da distância permitida
        if (Input.GetKeyDown(KeyCode.F) && distance <= activationDistance)
        {
            Tutorial.SetActive(false);

            // Verifica se o objeto a ser destruído foi atribuído
            if (objectToDestroy != null)
            {
                Destroy(objectToDestroy);
                FindAnyObjectByType<matadora>().Recarga = true;
            }
            else
            {
                Debug.LogWarning("Nenhum objeto foi atribuído no Inspector.");
              }
          }
        }
     }

Esse código e utilizado em todas caixas de munições pelo jogo, a única exceção e que alguns valores são alterados para algumas armas especificas. Ao final também existe o mesmo método para trocar de cena ao colidir, indo para a ultima parte dessa fase.

## Cabine(Sala do Chefão Gaius)
Aqui e a parte final da fase, onde o protagonista confronta o maquinista. Gaius fica parado durante toda cena, porém ele consegue arremessar blocos de carvões no jogador e puxa-lo com um gancho. Ao iniciar ou morrer, surge um diálogo (Utilizados praticamente da mesma maneira nas fases iniciais) e ao final do diálogo o método para trocar de cena e ativado e a ultima fase do jogo começa.
### Cabine
![bossferro](https://github.com/user-attachments/assets/a83fd9c0-e202-414a-a99c-03e4949953fd)
### Gaius
![Gaius](https://github.com/user-attachments/assets/195976d6-6097-4b90-a506-7dbe63102418)
### Scripts do Gaius
**Ataques do Gaius**<br>
Em resumo, esse código faz com que o chefão atire blocos de carvão e ganchos em direção ao jogador, ajustando a direção dos disparos conforme a posição do jogador e controlando a frequência dos ataques.<br>

      using UnityEngine;

    public class GaiusAtaque : MonoBehaviour
     {
    public GameObject carvaoPrefab; // Prefab do pedaço de carvão
    public GameObject ganchoPrefab; // Prefab do gancho
    public Transform firePoint; // Ponto de onde o carvão/gancho será disparado
    public float carvaoSpeed = 10f; // Velocidade do carvão
    public float ganchoSpeed = 15f; // Velocidade do gancho
    public float fireInterval = 2f; // Intervalo de disparo do carvão
    public float ganchoInterval = 5f; // Intervalo de disparo do gancho
    private float fireTimer = 0f;
    private float ganchoTimer = 0f;
    public double CarvaoDelay = 0;
    public double GanchoDelay = 0;

    private Animator animator;
    private SpriteRenderer spriteRenderer;
    private int GanchoHash = Animator.StringToHash("Gancho");
    private int ArremessoHash = Animator.StringToHash("Arremesso");

    private Transform player;
    private Vector2 direction;

    void Start()
        {
        player = GameObject.FindGameObjectWithTag("playplay").transform;

        animator = GetComponent<Animator>();
        spriteRenderer = GetComponent<SpriteRenderer>();
          }

        void Update()
        {
        // Atualiza os timers
        fireTimer += Time.deltaTime;
        ganchoTimer += Time.deltaTime;

        // Verifica a posição do player e ajusta o firePoint
        FlipFirePoint();

        // Dispara o carvão
        if (fireTimer >= fireInterval)
        {
            CarvaoDelay += Time.deltaTime;
            animator.SetBool(ArremessoHash, true);
            if (CarvaoDelay >= 0.8)
            {
                FireCarvao();
                fireTimer = 0f;
                CarvaoDelay = 0f;
            }
        }
        else 
        {
            animator.SetBool(ArremessoHash, false);
        }

        // Dispara o gancho
        if (ganchoTimer >= ganchoInterval)
        {
            GanchoDelay += Time.deltaTime;
            animator.SetBool(GanchoHash, true);
            if (GanchoDelay >= 0.4)
            {
                FireGancho();
                ganchoTimer = 0f;
                GanchoDelay = 0f;
            }
        }
        else
        {
            animator.SetBool(GanchoHash, false);
           }
       }

        void FlipFirePoint()
         {
        // Verifica se o player está à esquerda ou à direita do Gaiu
        if (player.position.x < transform.position.x)
        {
            // Player está à esquerda, reposiciona o firePoint à esquerda
            firePoint.localPosition = new Vector2(-Mathf.Abs(firePoint.localPosition.x), firePoint.localPosition.y);
        }
        else
        {
            // Player está à direita, reposiciona o firePoint à direita
            firePoint.localPosition = new Vector2(Mathf.Abs(firePoint.localPosition.x), firePoint.localPosition.y);
            }
        }

        void FireCarvao()
         {
        if (player != null)
        {
            // Calcula a direção na qual o player está
            direction = (player.position - firePoint.position).normalized;

            // Instancia o carvão e define sua direção inicial
            GameObject carvao = Instantiate(carvaoPrefab, firePoint.position, Quaternion.identity);
            Rigidbody2D rb = carvao.GetComponent<Rigidbody2D>();

            if (rb != null)
            {
                // Aplica a força para que o carvão se mova reto na direção calculada
                rb.velocity = direction * carvaoSpeed;
            }

            // Destroi o carvão após 3 segundos
            Destroy(carvao, 2f);
           }
       }

       void FireGancho()
        {
        if (player != null)
        {
            // Define a direção do gancho apenas para o lado esquerdo ou direito
            direction = (player.position.x < transform.position.x) ? Vector2.left : Vector2.right;

            // Instancia o gancho e define sua direção inicial
            GameObject gancho = Instantiate(ganchoPrefab, firePoint.position, Quaternion.identity);
            Rigidbody2D rb = gancho.GetComponent<Rigidbody2D>();

            if (rb != null)
            {
                // Remove a influência da gravidade
                rb.gravityScale = 0f;

                // Aplica a força para que o gancho se mova reto para a esquerda ou direita
                rb.velocity = direction * ganchoSpeed;
            }

            // Destroi o gancho após 2 segundos
            Destroy(gancho, 2f);
           }
       }
    }  
### Carvão
![carvao](https://github.com/user-attachments/assets/10d4dadd-5a89-4889-892c-f3520d06ce37)<br>
![Gaius_Arremesso4](https://github.com/user-attachments/assets/6048d96e-b51f-477c-ae3a-a105af5e8423)<br>
**Script do Carvão**<br>
Atrelado ao próprio carvão, a função desse código e para quando o carvão colidir com o player, empurrar ele para longe.

    using UnityEngine;

    public class Carvao : MonoBehaviour
    {
    public float pushForce = 150f; // Força com que o carvão empurra o player

    private void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("playplay"))
        {
            Rigidbody2D playerRb = collision.gameObject.GetComponent<Rigidbody2D>();
            if (playerRb != null)
            {
                // Calcula a direção de empurrar (do carvão para o player)
                Vector2 pushDirection = collision.transform.position - transform.position;
                pushDirection.Normalize();

                // Aplica uma força para empurrar o player
                playerRb.AddForce(pushDirection * pushForce, ForceMode2D.Impulse);
                
            }
            FindAnyObjectByType<movimento1>().vida -= 15f;
        }
      }
 
    }

### Gancho
![Gaius_Gancho10](https://github.com/user-attachments/assets/ac52569f-2225-4be3-8e59-ef95081b1785)<br>
**Script do Gancho**<br>
Esse código faz com que quando o Gancho colida com o "Player", ele puxe o jogador para perto do chefão. Além disso ele determina a distancia máxima do gancho assim como o dano causado.

    public GameObject gaiu; // Referência ao Gaiu, atribuída no Inspector
    public Vector2 teleportPosition = new Vector2(2.78f, -2.52f); // Posição para onde o player será teletransportado

    private void Update()
    {
        // Verifica se a posição X do gancho é menor ou igual a -0.90
        if (transform.position.x <= -6.00f)
        {
            Destroy(gameObject); // Destroi o gancho
            Debug.Log("Gancho destruído.");
        }
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        if (collision.gameObject.CompareTag("playplay"))
        {
            Debug.Log("Colidiu com o player! Teletransportando...");
            TeleportPlayer(collision.gameObject);
            FindAnyObjectByType<movimento1>().vida -= 5f;
        }
    }

       private void TeleportPlayer(GameObject player)
        {
        // Teleporta o player para a posição especificada
        player.transform.position = teleportPosition;
        Debug.Log("Player teletransportado para " + teleportPosition);
        }
    }