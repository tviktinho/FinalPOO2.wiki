Single Responsibility Principle (SRP)
O princípio da Responsabilidade Única afirma que uma classe deve ter apenas uma razão para mudar, o que significa que deve ter apenas uma tarefa ou responsabilidade.

A classe LivroProcuraController é um bom exemplo, pois é responsável apenas pela lógica de interface do usuário relacionada à busca e aluguel de livros, separando claramente essas responsabilidades da lógica de negócios ou acesso a dados.
Snippet de Código:
public class LivroProcuraController {
    @FXML
    private void onBuscarClick() {
        // Responsável apenas pela busca de livros, delegando a lógica de negócios para outras classes.
    }
}

Open-Closed Principle (OCP)
O Princípio Aberto-Fechado sugere que entidades de software (classes, módulos, funções, etc.) devem estar abertas para extensão, mas fechadas para modificação. Este princípio é uma meta de design que permite sistemas evoluírem com o mínimo de modificação em componentes existentes.

Snippet de Código:
public interface LivroObserver {
    void update(Livro livro);  // Método que permite extensão de notificações sem alterar a classe Livro.
}
