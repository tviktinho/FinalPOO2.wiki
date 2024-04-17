Singleton
Utilizamos o padrão Singleton para garantir uma única instância da classe GerenciadorBD, responsável pela gestão da conexão com o banco de dados.

Snippet de Código:
public class GerenciadorBD {
    private static GerenciadorBD instancia;
    public static synchronized GerenciadorBD getInstancia() {
        if (instancia == null) {
            instancia = new GerenciadorBD();
        }
        return instancia;
    }
}

Observer
O padrão de projeto Observer é utilizado para gerenciar a comunicação entre objetos de maneira que, quando um objeto muda seu estado, todos os seus dependentes são notificados e atualizados automaticamente. No sistema, esse padrão é empregado para gerenciar as notificações relacionadas às mudanças no estado dos livros, como alterações na quantidade disponível.

Contexto no Software:

Livro atua como o sujeito observável.
IndexController atua como um observador, que recebe atualizações quando mudanças ocorrem.
Snippet de Código:
public class Livro {
    private List<LivroObserver> observers = new ArrayList<>();

    public void addObserver(LivroObserver observer) {
        observers.add(observer);
    }

    public void notifyObservers() {
        for (LivroObserver observer : observers) {
            observer.update(this);
        }
    }
}

Mediator
O padrão Mediator é utilizado para reduzir o acoplamento complexo entre objetos, centralizando a forma como diferentes objetos interagem. No nosso sistema, BibliotecaMediator facilita a interação entre Usuario e Livro ao centralizar a lógica de aluguel de livros, garantindo que todas as operações sejam gerenciadas por um mediador único.

Contexto no Software:

BibliotecaMediator age como mediador para operações de aluguel entre os objetos Usuario e Livro.
Snippet de Código:

public class BibliotecaMediator {
    public boolean alugarLivro(Usuario usuario, Livro livro) {
        return true;  
    }
}
