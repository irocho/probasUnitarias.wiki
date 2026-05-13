```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import com.contornos.Exame;

public class ExameTest {
    @Test
    public void testSobresaliente() {
        Exame exame = new Exame("Ana", 9.5);
        assertEquals("Sobresaliente", exame.calcularResultado());
    }

    @Test
    public void testNotable() {
        Exame exame = new Exame("Pedro", 8.0);
        assertEquals("Notable", exame.calcularResultado());
    }

    @Test
    public void testAprobado() {
        Exame exame = new Exame("Laura", 6.0);
        assertEquals("Aprobado", exame.calcularResultado());
    }

    @Test
    public void testSuspenso() {
        Exame exame = new Exame("Marcos", 3.0);
        assertEquals("Suspenso", exame.calcularResultado());
    }

    @Test
    public void testNotaLimite() {
        Exame exame = new Exame("Sara", 5.0);
        assertEquals("Aprobado", exame.calcularResultado());
    }
}
```