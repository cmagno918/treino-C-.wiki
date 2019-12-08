namespace calculadora_Aula
{
    class Program
    {
        
        
            static int calcular()
            {
                int a = 1;
                int b = 2;
                int c = a + b;
                return c;
            }
           
            public static void Tabuada(int numero)
            {
                Console.WriteLine("===============Calculo da tabuada do "+numero+"=======================");
                for (int i = 1; i <= 10; i++)
                {
                    Console.WriteLine(numero + "X" + i + "=" + (numero * i));
                }
                Console.WriteLine("======================================");
            }
            private static void lerArquivos(int numeroArquivo)
        
            
            {
                string arquivoComCaminho = @"C:\arquivos\arq" + numeroArquivo + ".txt";
                Console.WriteLine("===========Lendo Arquivo============\n" +arquivoComCaminho+ "\n==============");
                if (File.Exists(arquivoComCaminho))
                {
                    using (StreamReader arquivo = File.OpenText(arquivoComCaminho))
                    {
                        string linha;
                        while ((linha = arquivo.ReadLine()) != null)
                        {
                            Console.WriteLine(linha);
                        }
                    }
                }

                string arquivoComCaminho2 = @"C:\arquivos\arq" + (numeroArquivo + 1) + ".txt";
                if (File.Exists(arquivoComCaminho2))
                {
                    lerArquivos(numeroArquivo + 1);
                }
            }
        private static void CalcularMediaAlunos()
        {
            Console.WriteLine("Digite o nome do aluno ");
            string nome = Console.ReadLine();
            int qtdNotas = 3;
            Console.WriteLine("Digite as " + qtdNotas + " notas do aluno " + nome);

            List<int> notas = new List<int>();
            int totalNotas = 0;
            for (int i = 1; i <= qtdNotas; i++)
            {
                Console.Write("Digite a nota numero " + i + "=" );
                int nota = int.Parse(Console.ReadLine());
                totalNotas += nota;
                notas.Add(nota);

            }
            int media = totalNotas / notas.Count;
            Console.WriteLine("A média do aluno " + nome + " é " + media);
            Console.WriteLine("Suas notas são:\n ");
            foreach (int nota  in notas)
            {
                Console.WriteLine("Nota:" + nota + "\n");
            }

            







        }
            private static void Calculadora2()
        {
            double num1, num2;
            string tmp;

            Console.WriteLine("Digite o primeiro número");
            tmp = Console.ReadLine();
            num1 = int.Parse(tmp);

            Console.WriteLine("Digite o segundo número");
            tmp = Console.ReadLine();
            num2 = int.Parse(tmp);

            double resultado;

            resultado = num1 * num2;
            Console.WriteLine("O resultado da sua multiplicação é: " + resultado);

            resultado = num1 + num2;
            Console.WriteLine("========================================");
            Console.WriteLine("O resultado da sua soma é: " + resultado);
            Console.WriteLine("========================================");

            resultado = num1 - num2;
            Console.WriteLine("========================================");
            Console.WriteLine("O resultado da sua Subtração é: " + resultado);
            Console.WriteLine("========================================");


            resultado = num1 / num2;
            Console.WriteLine("========================================");
            Console.WriteLine("O resultado da sua Divisão é: " + resultado);
            Console.WriteLine("========================================");
            Console.WriteLine();
            Console.Read();
        }

            private static void Menu()
         {
            {
                while (true)
                {
                    string mensagem = "Olá usuário, bem vindo" +
                        "\nDigite a opção desejada e depois aperte o Enter para acessar" +
                        "\n0 - Para sair do programa" +
                        "\n1 - Para ler o TXT" +
                        "\n2 - Para executar a tabuada" +
                        "\n3 - Calcular a média do aluno" +
                        "\n4 - Aperte para acessar a calculadora";
                    Console.WriteLine(mensagem);

                    int valor = int.Parse(Console.ReadLine());

                    if (valor == SAIDA_PROGRAMA)
                    {
                        Environment.Exit(0);
                    }
                    else if (valor == LER_ARQUIVOS)
                    {
                        Console.WriteLine("========== Opção Ler TXT ===============");
                        lerArquivos(1);
                        Console.WriteLine("\n=============================================\n");
                    }
                    else if (valor == TABUADA)
                    {
                        Console.WriteLine("========== Opção Tabuada ===============");
                        Console.WriteLine("Digite o número que deseja na tabuada");
                        int numero = int.Parse(Console.ReadLine());
                        Tabuada(numero);
                        Console.WriteLine("\n=============================================\n");
                    }
                    else if (valor == CALCULO_MEDIA)
                    {
                        CalcularMediaAlunos();
                        Console.WriteLine("\n=============================================\n");
                    }
                    else if (valor == CALCULADORA2)
                    {
                        Calculadora2();
                        Console.WriteLine("\n============================================\n");

                    }

                    else
                    {
                        Console.WriteLine("Opção invalida digite novamente ");
                        Console.WriteLine("\n=============================================\n");
                    }

                }

                
            }

        }
            public const int SAIDA_PROGRAMA = 0;
            public const int LER_ARQUIVOS = 1;
            public const int TABUADA = 2;
            public const int CALCULO_MEDIA = 3;
            public const int CALCULADORA2 = 4;



        static void Main(string[] args)
        {
            
            Menu();
        }
       
    } 

            
            
            
        }
