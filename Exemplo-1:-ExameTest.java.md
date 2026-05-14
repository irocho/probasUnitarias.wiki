```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import com.contornos.Exame;

public class ExameTest {
    @Test
    public void testSobresaliente() {
        Exame exameAna = new Exame("Ana", 9.5);
        assertEquals("Sobresaliente", exameAna.calcularResultado());
    }

    @Test
    public void testNotable() {
        Exame exame = new Exame("Pedro", 8.0);
        assertEquals("Notable", exame.calcularResultado());
    }

    @Test
    public void testAprobado() {
        Exame examePedro = new Exame("Laura", 6.0);
        assertEquals("Aprobado", examePedro.calcularResultado());
    }

    @Test
    public void testSuspenso() {
        Exame exameMarcos = new Exame("Marcos", 3.0);
        assertEquals("Suspenso", exameMarcos.calcularResultado());
    }

    @Test
    public void testNotaLimite() {
        Exame exameSara = new Exame("Sara", 5.0);
        assertEquals("Aprobado", exameSara.calcularResultado());
    }
}
```