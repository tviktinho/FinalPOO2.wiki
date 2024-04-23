# Singleton
Utilizamos o padrão Singleton para garantir uma única instância da classe GerenciadorBDFacede, responsável pela gestão da conexão com o banco de dados.

Snippet de Código:
public class GerenciadorBDFacede {
    private static GerenciadorBDFacede instancia;

    private GerenciadorBDFacede() { ... }

    public static synchronized GerenciadorBDFacede getInstancia() {
        if (instancia == null) {
            instancia = new GerenciadorBDFacede();
        }
        return instancia;
    }
}

# Factory
O padrão Factory é usado no sistema para encapsular a lógica de criação de objetos, permitindo a criação de diferentes tipos de objetos com interfaces comuns sem especificar suas classes concretas. Aplicamos este padrão para a criação de objetos Editora, facilitando a expansão e manutenção do sistema ao adicionar novos tipos de editoras ou modificar as existentes sem alterar o código cliente.

Snippet de Código:
public interface EditoraFactory {
    Editora createEditora(String nome);
}

public class ConcretaEditoraFactory implements EditoraFactory {
    @Override
    public Editora createEditora(String nome) {
        return new Editora(nome);
    }
}

# Facade
O padrão Facade é implementado através da classe GerenciadorBDFacede para fornecer uma interface simplificada aos complexos subsistemas do banco de dados. Isso permite aos clientes operarem com complexas operações de maneira mais simples, organizando melhor o código e reduzindo dependências cruzadas.

Snippet de Código:
public class GerenciadorBDFacede {
    // Facade oferece métodos simplificados para operações complexas
    public void registrarUsuario(String nome, String email) {
        Usuario usuario = new Usuario(nome, email);
        usuarios.add(usuario);
    }
}

# Observer
Utilizamos o padrão Observer para permitir que objetos interessados sejam notificados sobre mudanças em objetos observáveis sem estarem diretamente acoplados a eles. No nosso projeto, IndexController observa mudanças nos Livros, permitindo atualizar a UI de forma reativa quando o estado de um livro muda.

Snippet de Código:
public interface LivroObserver {
    void update(Livro livro);
}

public class IndexController implements LivroObserver {
    @Override
    public void update(Livro livro) {
        // Atualiza UI 
    }
}

# Mediator
O padrão Mediator é usado para centralizar a comunicação complexa e distribuída entre objetos relacionados, promovendo um acoplamento mais fraco e evitando que os objetos se comuniquem diretamente. O BibliotecaMediator gerencia a interação entre Usuarios e Livros, como no processo de aluguel de livros.

Snippet de Código:
public class BibliotecaMediator implements AluguelLivroMediator {

	@Override
	public boolean alugarLivro(Usuario usuario, Livro livro) {
		if (livro.getQuantidade() > 0) {
            livro.setQuantidade(livro.getQuantidade() - 1);
            System.out.println("Livro alugado com sucesso por: " + usuario.getNome());
            return true;
        } else {
            System.out.println("Livro não está disponível para aluguel.");
            return false;
        }
	}
}

