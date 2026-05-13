```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import com.contornos.Semaforo;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class SemaforoTest {

    @Test
    public void testPodesPasarEnVerde() {
        Semaforo semaforo = new Semaforo("verde");
        assertTrue(semaforo.podesPasar());
    }

    @Test
    public void testNonPodesPasarEnVermello() {
        Semaforo semaforo = new Semaforo("vermello");
        assertFalse(semaforo.podesPasar());
    }

    @Test
    public void testTesQuePararEnVermello() {
        Semaforo semaforo = new Semaforo("vermello");
        assertTrue(semaforo.tesQueParar());
    }

    @Test
    public void testNonTesQuePararEnVerde() {
        Semaforo semaforo = new Semaforo("verde");
        assertFalse(semaforo.tesQueParar());
    }
}

```