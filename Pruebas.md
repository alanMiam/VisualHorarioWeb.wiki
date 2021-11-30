Se realizaron pruebas para determinar la funcionalidad de la clase 'Encriptacion':

----------------------------------------------------------------------------------
 @Test
    public void testPass(){
        assertEquals("Y29udHJh", encripta.code("contra"));
    }
    
     @Test
    public void testPass1(){
        assertEquals("contra", encripta.decode(encripta.code("contra")));
    }
    
    @Test
    public void testPass2(){
        assertEquals("Y29udHJh", encripta.code("contraseña"));
    }
    
     @Test
    public void testPass3(){
        assertEquals("contraseña", encripta.decode(encripta.code("contraseña")));
    }
    
    @Test
    public void testPass4(){
        assertEquals("caramba", encripta.decode(encripta.code("caramba")));
    }

-------------------------------------------------------------------------------------
Se determina la fiabilidad de la clase al realizar pruebas de caja negra y blanca.