# 1. Padrão Singleton: 
**Garante que uma classe tenha apenas uma instância e fornece um ponto de acesso global a ela. No software da loja de celulares, esse padrão é usado para instanciar os fabricantes de celulares, como Apple e Samsung, garantindo que exista apenas uma instância de cada fabricante no sistema. Isso é útil para representar entidades únicas como uma empresa específica, garantindo que todos os usos dessa instância estejam consistentemente referenciando a mesma e única entidade.**

    public interface FabricanteCelular {
    
    public Celular constroiCelular( String modelo );

    }

    public class FabricanteCelularSingleton {
    
    private static FabricanteCelular apple;
    private static FabricanteCelular samsung;
      
    public static FabricanteCelular getInstance(String tipo){
        
        if(tipo.equals("apple")){
            if(apple == null)
                apple = new Apple();
            return apple;
        }
        else {
            if(samsung == null)
                samsung = new Samsung();
            return samsung;
        }
      }    
    }

# 2. Padrão Factory(Fábrica):
**Define uma interface para criar um objeto, mas deixa que as subclasses decidam que classe instanciar. Esse padrão é usado para construir diferentes tipos de celulares (por exemplo, "iPhoneS", "Galaxy8"). O uso desse padrão facilita a expansão para mais tipos de celulares sem modificar o código existente, promovendo a flexibilidade e a reutilização.**

     public interface Celular { 
  
     public void fazLigacao();  
     public void tiraFoto();

    }

     public class Apple implements FabricanteCelular {
    
     @Override
     public Celular constroiCelular(String modelo){
        if(modelo.equals("iphones")){
            return new IphoneS(4999.99);
        }
        return null;
       }
     }

     public class Samsung implements FabricanteCelular {

     @Override
     public Celular constroiCelular(String modelo) {
         if(modelo.equals("galaxy8")){
             return new Galaxy8(6999.99);
         }
         return null;
       }
     }

     public class Galaxy8 implements Celular {
    
      private double preco;

      public Galaxy8(double preco) {
        this.preco = preco;
      }

     @Override
     public void fazLigacao() {
        System.out.println("Galaxy8 fazendo ligação..");
     }

     @Override
     public void tiraFoto() {
        System.out.println("Galaxy8 tirando foto..");
     }
    
     @Override
     public void faceID() {
        System.out.println("Galaxy 8 não suporta faceID..");
     }

     @Override
     public double getPreco() {
        return this.preco;
      }
    }

     public class IphoneS implements Celular {
    
     private double preco;

     public IphoneS(double preco) {
        this.preco = preco;
     }
    
     @Override
     public void fazLigacao() {
        System.out.println("IphoneS fazendo ligação..");
     }

     @Override
     public void tiraFoto() {
        System.out.println("IphoneS tirando foto..");
     }
    
     @Override
     public void faceID() {
        System.out.println("IphoneS não suporta faceID..");
     }
    
     @Override
     public double getPreco() {
        return this.preco;
     }  
    }

# 3. Padrão Decorator:
**Permite adicionar novas funcionalidades a um objeto de forma dinâmica. No sistema, este padrão é utilizado para adicionar o recurso FaceID aos modelos de celulares sem alterar as classes originais dos celulares. Isso fornece uma maneira flexível de compor comportamentos, estendendo as capacidades dos celulares de maneira limpa e escalável.**

    public interface Celular {
     public void fazLigacao();
     public void tiraFoto();
     public void faceID(); //adicionar funcionalidade com decorator
     public double getPreco(); //adicionar método para obter o preço
    }

    public class ToppingDecorator implements Pizza {
    
    Pizza pizza;
    
    public ToppingDecorator(Pizza pizza) {
        this.pizza = pizza;
    }

    @Override
    public double custo() {
        return pizza.custo();
    }

    @Override
    public String getDescricao() {
        return pizza.getDescricao();
      }    
    }

    public class FaceIDDecorator extends CelularDecorator {
    
    private static final double CUSTO_EXTRA = 500.0;  // Custo extra para adicionar o FaceID

    public FaceIDDecorator(Celular celular) {
        super(celular);
    }

    @Override
    public void faceID() {
        super.faceID();
        System.out.println("FaceID adquirido com sucesso(custo extra de R$500.00).");
    }

    @Override
    public double getPreco() {
        return super.getPreco() + CUSTO_EXTRA;
     }
    }


# 4. Padrão Strategy: 
**Define uma família de algoritmos, encapsula cada um deles e os torna intercambiáveis. O padrão deixa o algoritmo variar independentemente dos clientes que o utilizam. No contexto do sistema, esse padrão é aplicado para as estratégias de pagamento (como cartão de crédito e PIX), permitindo mudar facilmente a estratégia de pagamento sem alterar o carrinho de compras.**

    public class IphoneS implements Celular {
     private double preco;

    public IphoneS(double preco) {
        this.preco = preco;
    }
    
    @Override
    public void fazLigacao() {
        System.out.println("IphoneS fazendo ligação..");
    }

    @Override
    public void tiraFoto() {
        System.out.println("IphoneS tirando foto..");
    }
    
    @Override
    public void faceID() {
        System.out.println("IphoneS não suporta faceID..");
    }
    
    @Override
    public double getPreco() {
        return this.preco;
     }
    
    }

     public class Galaxy8 implements Celular {
    
      private double preco;

      public Galaxy8(double preco) {
        this.preco = preco;
      }

     @Override
     public void fazLigacao() {
        System.out.println("Galaxy8 fazendo ligação..");
     }

     @Override
     public void tiraFoto() {
        System.out.println("Galaxy8 tirando foto..");
     }
    
     @Override
     public void faceID() {
        System.out.println("Galaxy 8 não suporta faceID..");
     }

     @Override
     public double getPreco() {
        return this.preco;
      }
    }

    public interface PagamentoStrategy {
     public void pagar(double valor);
     }

    public class PixPagamento implements PagamentoStrategy {
    private static final double DESCONTO = 0.10;  // 10% de desconto

    @Override
    public void pagar(double valor) {
        double valorComDesconto = valor * (1 - DESCONTO);
        System.out.println("Pagando R$" + valorComDesconto + " com PIX (desconto de 10% aplicado).");
     }
    }

    public class CartaoPagamento implements PagamentoStrategy {
    @Override
    public void pagar(double valor) {
        System.out.println("Pagando R$" + valor + " com cartão de crédito.");
     }
    }

    public class CarrinhoDeCompras {
    private List<Celular> celulares;
    private PagamentoStrategy pagamentoStrategy;

    public CarrinhoDeCompras(PagamentoStrategy pagamentoStrategy) {
        this.celulares = new ArrayList<>();
        this.pagamentoStrategy = pagamentoStrategy;
    }

    public void adicionarCelular(Celular celular) {
        celulares.add(celular);
    }

    public void removerCelular(Celular celular) {
        celulares.remove(celular);
    }

    public double calcularTotal() {
        double total = 0;
        for (Celular celular : celulares) {
            total += celular.getPreco();
        }
        return total;
    }

    public void pagar() {
        double total = calcularTotal();
        pagamentoStrategy.pagar(total);
    }

    public void setPagamentoStrategy(PagamentoStrategy pagamentoStrategy) {
        this.pagamentoStrategy = pagamentoStrategy;
     }
    }
# 5. Padrão Observer: 
**Define uma dependência um-para-muitos entre objetos, de forma que quando um objeto muda de estado, todos os seus dependentes são notificados e atualizados automaticamente. No seu sistema, esse padrão é usado para monitorar mudanças nos objetos loja e cliente, controlando quem entra e sai da loja. Clientes são 'observadores' e a loja é o 'sujeito' que notifica os clientes de mudanças (como abrir ou fechar a loja).**

    public interface Sujeito {
    void registerObserver(Observer observer);
    void removeObserver(Observer observer);
    void notifyObservers(String message);
    }

    public interface Observer {
    void update(String message);
    }

    public class Cliente implements Observer {
    private String nome;

    public Cliente(String nome) {
        this.nome = nome;
    }

    @Override
    public void update(String message) {
        System.out.println("Cliente " + nome + " recebeu a atualização: " + message);
     }
    }

    public class Loja implements Sujeito {
    private List<Observer> observers = new ArrayList<>();

    @Override
    public void registerObserver(Observer observer) {
        observers.add(observer);
    }

    @Override
    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers(String message) {
        for (Observer observer : observers) {
            observer.update(message);
        }
    }

    public void abrirLoja() {
        notifyObservers("A loja está aberta!");
    }

    public void fecharLoja() {
        notifyObservers("A loja está fechada!");
    }

    public void entrarCliente(String nomeCliente) {
        notifyObservers("O cliente " + nomeCliente + " entrou na loja.");
    }

    public void sairCliente(String nomeCliente) {
        notifyObservers("O cliente " + nomeCliente + " saiu da loja.");
     }
    }

