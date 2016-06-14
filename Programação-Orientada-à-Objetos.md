* Classes e Objetos

> Classe é um artefato de código-fonte onde são definidas características e comportamentos.
> Objeto é uma instância de determinada classe.

```java
    public class ContaCorrente {
   
        // característica
        private BigDecimal saldo;

        // comportamento
        private void debita(BigDecimal valor) {
            saldo = saldo.subtract(valor);
        }
    }
```

* Herança

> Permite o reuso de código.

```java
    public class Conta {
        private int numero;

        public Conta(int numero) {
            this.numero = numero;
        }

        public int getNumero() {
           return numero;
        }
    }

    public class ContaCorrente extends Conta{
   
        // característica encapsulada
        private BigDecimal saldo;

        public ContaCorrente(int numero) {
            super(numero);
        }

        // comportamento
        private void debita(BigDecimal valor) {
            // encapsulamento não permite fazer besteira
            if(saldo.compareTo(BigDecimal.ZERO) == 0) {
                throw new SaldoInsuficienteException("Seu saldo é " + saldo);
            }
            saldo = saldo.subtract(valor);
        }
    }
```

* Encapsulamento

> Encapsular é "esconder" os atributos de uma classe para evitar o uso indevido de determinado comportamento.

```java
    public class ContaCorrente {
   
        // característica encapsulada
        private BigDecimal saldo;

        // comportamento
        private void debita(BigDecimal valor) {
            // encapsulamento não permite fazer besteira
            if(saldo.compareTo(BigDecimal.ZERO) == 0) {
                throw new SaldoInsuficienteException("Seu saldo é " + saldo);
            }
            saldo = saldo.subtract(valor);
        }
    }
```

* Polimorfismo

> Se dá pela diferença de ação em um comportamento presente em subclasses que herdam de uma mesma classe.

```java
    public interface ContaCartao {
        boolean possuiSaldoDisponivel();
    }

    public class ContaCartaoChinelo implements ContaCarta {
        private BigDecimal saldo;
        @Override
        public boolean possuiSaldoDisponivel() {
            return saldo.compareTo(BigDecima.ZERO) > 0;
        }
    }

    public class ContaCartaoMasterBlack implements ContaCarta {
        private BigDecimal saldo;
        @Override
        public boolean possuiSaldoDisponivel() {
            return true;
        }
    }
```

* Coesão

> Coesão é um conceito que está relacionado à correta divisão de responsabilidades entre os componentes de um sistema.

```java
    public class Programa implements BaixaCoesao {

        public void salvaEmBanco() {}

        public void mostraFormulario() {}

        public void geraSaldo() {}
    }

    public class Programa implements AltaCoesao {

        private BancoDadosOracle dbOracle;
        
        public void mostraFormulario() {}

        public void submeteFormulario() {
            dbOracle.salvaEmBanco();
        }
    }
```

* Acoplamento

> Acoplamento é o nível de dependência entre componentes de software, no caso de sistemas orientados à objetos. Quanto maior for a dependência entre as classes, mais difícil se torna a manutenção entre elas sem quebrar seu funcionamento. 
> Como forma de evitar o alto acoplamento é foi criado o conceito de inversão de controle.

```java
    public class Programa implements AltaCoesao, AltoAcoplamento {
        private BancoDadosOracle dbOracle;
        
        public void mostraFormulario() {}

        public void submeteFormulario() {
            dbOracle.salvaEmBanco();
        }
    }

    public class Programa implements AltaCoesao, BaixoAcoplamento {
        // Utiliza injeção de dependência para injetar uma instância de banco de dados
        // Se mudar de postgresql para oracle terá menor impacto no sistema.
        @Inject @BancoDados
        private IBancoDados db;
        
        public void mostraFormulario() {}

        public void submeteFormulario() {
            db.salvaEmBanco();
        }
    }
```