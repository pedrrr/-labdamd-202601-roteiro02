Reflexão
1. Entre os tipos de transparência implementadas, a de realocação aparenta ser a mais difícil de implementar seguramente. Diferente da migração, onde o processo já terminou e apenas o estado precisa ser recuperado, a realocação precisa manter a continuidade de uma conexão. Na implementação da tarefa, isso envolveu bufferizar mensagens em _message_buffer, reconectar a outro endpoint e reenviar mensagens na ordem correta e, mesmo assim, ainda há a possibilidade de duplicação ou perda causadas por falhas de rede ou mensagens em trânsito.

2. Um exemplo a ser citado são jogos online, como Deadlock, um MOBA third-person shooter. Nele, o jogador tem acesso à informações de conexão com o servidor e também sobre o estado do servidor conectado em questão. Nesse sentido, informações como ping, net jitter, e estado do servidor são cruciais para permitir que o usuário entenda que há um problema de rede e pode tomar ações, como tentar uma reconexão e evitar jogadas arriscadas. Se o sistema escondesse completamente a distribuição, o jogador não perceberia quando um servidor está degradado ou com alta latência, o que geraria frustração. 

3. O uso de async/await introduziu o conceito de operações assíncronas não bloqueantes. Esse modelo permite que o programa continue executando enquanto espera eventos externos, como respostas de rede. Na Tarefa 7 ao invés de esconder completamente atrasos ou falhas, o sistema pode expor estados assíncronos ao cliente. Isso evita bloquear a aplicação e torna o comportamento mais previsível. Portanto, async/await ajuda a lidar explicitamente com latência e falhas, em vez de tentar mascará-las totalmente.

4. A Tarefa 6 usa multiprocessing porque o GIL do CPython impede que duas threads executem bytecode Python simultaneamente no mesmo processo. Isso significa que, usando threading, uma race condition pode não aparecer de forma consistente, pois o GIL acaba serializando parte da execução. Com multiprocessing, cada processo possui seu próprio espaço de memória e seu próprio GIL, permitindo execução realmente paralela. Assim, quando ambos os processos acessam o mesmo recurso externo (como o saldo armazenado no Redis), a race condition se torna reproduzível, representando melhor o comportamento de sistemas distribuídos.

5. Dentre os exercícios implementados, o que mais captou meu interesse foi o primeiro, relacionado à transparência de acesso. Considerando que, até então, não tinha tido contato com Python, achei interessante ver a forma em que a linguagem lida com ferramentas da programação como herança e polimorfismo e também o princípio Open/Closed sendo respeitado. Nesse sentido, foi interessante ver a forma que esses princípios da programação são usados para abstrair a lógica de acesso a dados em uma aplicação.  

Tarefas

1. Tranparência de acesso
1.1 O código cliente é imutável, independentemente da forma de acesso definida. Seguindo o princípio Open/Closed ao implementar 
get_repo_from_env().
1.2 get_repo_from_env() delega o método de seleção do backend com base no valor encontrado. ConfigRepository define o comportamento das classes de repositóprio que o implementam, permitindo o polimorfismo e a utilização do método get() pelo código cliente de forma "cega" à configuração de backend atual. 

2. Tranparência de localização 
2.1 Seria necessária que a consulta do dicionário de serviço fosse feita em um serviço externo, não hardcoded como no caso.
2.2 ZooKeeper e etcd

3. Transparência de migração 
3.1 Demonstra que aplicações stateless podem assumir o procesos iniciado por outras instâncias ao acessar sessões armazenadas externamente
3.2 Diferentes processos não podem compartilhar memória, sua instância é isolada por processo.

4. Transparência de realocação 
4.1 diferentemente da migração, que trata do "transporte" de estados de processos já finalizados entre diferentes instâncias da aplicação, a transparência de realocação realiza esse transporte em processos ainda não finalizados, o que dificulta sua implmentação.
4.2 O _message_buffer só garante que mensagens tentem ser reenviadas, mas não assegura exactly-once delivery. Um cenário onde a duplicação é possível é a realozação do processo de envio de uma mensagem durante o intervalo entre o envio da mensagem para o servidor e a resposta de recebimento desta mensagem. 
4.3 Pois estados explicitos clarificam a atual situação do processo e evita ambiguidade 
4.4 Kubernetes 

5. 
5.1 O código não implementa read_your_writes, uma das alternativas para a implementação seria fazer com que, após que um cliente faz write, as próximas leituras dele vão para o master.
5.2 A implementação antiga corria o risco de uma iteração recursiva infinita

6. 
6.1 O GIL do CPython permite que apenas uma thread execute bytecode Python por vez dentro do mesmo processo, uma race condition com threading pode nao se manifestar de forma reproduzivel.
6.2 threading.Lock() funciona apenas dentro do mesmo processo e não coordena processo diferentes, o lock distribuido permite que ambos os processos consultam o mesmo estado de lock.
6.3 Se o processo travar antes do finally teríamos um deadlock permanente. o TTL cria o lock apenas se não existir, e faz com que expire automaticamente após 5 segundos. Existe risco residual mesmo com TTL. 
