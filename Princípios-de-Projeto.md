# Single Responsibility Principle (SRP)
O princípio da Responsabilidade Única afirma que uma classe deve ter apenas uma razão para mudar, o que significa que deve ter apenas uma tarefa ou responsabilidade.

A classe LivroProcuraController é um bom exemplo, pois é responsável apenas pela lógica de interface do usuário relacionada à busca e aluguel de livros, separando claramente essas responsabilidades da lógica de negócios ou acesso a dados.
Snippet de Código:
```java
public class LivroProcuraController {
    @FXML
    private void onBuscarClick() {
        // Responsável apenas pela busca de livros
    }
}
```
# Open-Closed Principle (OCP)
O Princípio Aberto-Fechado sugere que entidades de software (classes, módulos, funções, etc.) devem estar abertas para extensão, mas fechadas para modificação. Este princípio é uma meta de design que permite sistemas evoluírem com o mínimo de modificação em componentes existentes.

Snippet de Código:
```java
public interface LivroObserver {
    void update(Livro livro);  // Método que permite extensão de notificações sem alterar a classe Livro.
}
```
# Encapsulamento 
Os detalhes internos das classes, como o manuseio de dados dentro da classe GerenciadorBDFacede, são ocultados de outras classes, que interagem com essa classe através de métodos públicos bem definidos.

Snippet de Código: (no caso seria a classe gerenciador inteira, mas coloquei só um pedaço)
```java
public class GerenciadorBDFacede {
    private static GerenciadorBDFacede instancia;
    private List<Usuario> usuarios;
    private List<Livro> livros;

    private GerenciadorBDFacede() {
        this.usuarios = new ArrayList<>();
        this.livros = new ArrayList<>();
        // Preenchimento inicial das listas
    }

    public static synchronized GerenciadorBDFacede getInstancia() {
        if (instancia == null) {
            instancia = new GerenciadorBDFacede();
        }
        return instancia;
    }

    public void adicionarUsuario(Usuario usuario) {
        this.usuarios.add(usuario);
    }

    public List<Usuario> getUsuarios() {
        return new ArrayList<>(this.usuarios);
    }
}
```