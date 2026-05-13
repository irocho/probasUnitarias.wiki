```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import com.contornos.Carrito;


public class CarritoTest {

    @Test
    public void testContarProdutos() {
        Carrito carrito = new Carrito(new String[]{"Leite", "Pan", "Ovos"});
        assertEquals(3, carrito.contarProdutos());
    }

    @Test
    public void testContenProduto() {
        Carrito carrito = new Carrito(new String[]{"Leite", "Pan", "Ovos"});
        assertTrue(carrito.conten("Pan"));
    }

    @Test
    public void testNonContenProduto() {
        Carrito carrito = new Carrito(new String[]{"Leite", "Pan", "Ovos"});
        assertFalse(carrito.conten("Auga"));
    }

    @Test
    public void testCarritoBaleiro() {
        Carrito carrito = new Carrito(new String[]{});
        assertTrue(carrito.estaBaleiro());
    }

    @Test
    public void testCarritoNonBaleiro() {
        Carrito carrito = new Carrito(new String[]{"Leite"});
        assertFalse(carrito.estaBaleiro());
    }
}
```