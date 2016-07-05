## Set up

In order to use the _Client Test Runner_ you need to set up the following configurations : 

1. The item compiler, in `config/taoQtiItem/compilerClass.conf.php`
    ```php
    return 'oat\\taoQtiItem\\model\\QtiJsonItemCompiler';
    ```

2. The delivery container, in `config/taoDelivery/deliveryServer.conf.php`
    ```php
    'deliveryContainer' => 'oat\\taoDelivery\\helper\\container\\DeliveryClientContainer'
    ```

3. The test session, in `config/taoQtiTest/testRunner.conf.php`
    ```php
   'test-session' => 'oat\\taoQtiTest\\models\\runner\\session\\TestSession', 
    ```