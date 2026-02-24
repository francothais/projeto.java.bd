# projeto.java.bd
sql pgadmin
CREATE DATABASE streaming_db;

CREATE TABLE midia (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    tipo VARCHAR(20) NOT NULL,
    duracao INTEGER NOT NULL
);
----------------------------------------------------------------------------
private static final String URL = "jdbc:postgresql://localhost:5432/streaming_db";
private static final String USER = "thais";
private static final String PASSWORD = "3456";

--------------------------------------------------------

java vs code

public abstract class Midia {
    protected int id;
    protected String titulo;
    protected int duracao;

    public Midia(int id, String titulo, int duracao) {
        this.id = id;
        this.titulo = titulo;
        this.duracao = duracao;
    }

    public String getTitulo() { return titulo; }
    public int getDuracao() { return duracao; }

    public abstract void reproduzir();
}
----------------------------------------------------
public class Filme extends Midia {
    public Filme(int id, String titulo, int duracao) {
        super(id, titulo, duracao);
    }

    @Override
    public void reproduzir() {
        System.out.println("Reproduzindo filme: " + titulo + " (" + duracao + " min)");
    }
}
------------------------------------------------------
public class Serie extends Midia {
    public Serie(int id, String titulo, int duracao) {
        super(id, titulo, duracao);
    }

    @Override
    public void reproduzir() {
        System.out.println("Reproduzindo série: " + titulo + " (" + duracao + " min por episódio)");
    }
}
-------------------------------------------------------
public class Musica extends Midia {
    public Musica(int id, String titulo, int duracao) {
        super(id, titulo, duracao);
    }

    @Override
    public void reproduzir() {
        System.out.println("Reproduzindo música: " + titulo + " (" + duracao + " min)");
    }
}
-------------------------------------------------------=
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class Conexao {

    private static final String URL = "jdbc:postgresql://localhost:5432/streaming_db";
    private static final String USER = "thais";
    private static final String PASSWORD = "3456";

    public static Connection conectar() {
        try {
            return DriverManager.getConnection(URL, USER, PASSWORD);
        } catch (SQLException e) {
            System.out.println("Erro na conexão com o banco!");
            e.printStackTrace();
            return null;
        }
    }
}
--------------------------------------------------------------
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;

public class Cadastro {
    public void cadastrar(Midia m) {
        String sql = "INSERT INTO midia (titulo, tipo, duracao) VALUES (?, ?, ?)";
        try (Connection conn = Conexao.conectar();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, m.getTitulo());
            ps.setString(2, m.getClass().getSimpleName().toLowerCase());
            ps.setInt(3, m.getDuracao());
            ps.executeUpdate();
            System.out.println("Cadastro realizado!");
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
--------------------------------------------------------------------
public class Main {
    public static void main(String[] args) {
        Cadastro cadastro = new Cadastro();

        Midia f1 = new Filme(1, "Vingadores", 120);
        Midia s1 = new Serie(2, "Stranger Things", 50);
        Midia m1 = new Musica(3, "Imagine", 3);

        cadastro.cadastrar(f1);
        cadastro.cadastrar(s1);
        cadastro.cadastrar(m1);

        f1.reproduzir();
        s1.reproduzir();
        m1.reproduzir();
    }
}
