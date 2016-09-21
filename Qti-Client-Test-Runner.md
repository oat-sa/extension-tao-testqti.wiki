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

You may adapt the following script to set these values:

```php
class SetNewTestRunner extends \common_ext_action_InstallAction
{
    public function __invoke($params)
    {
        $deliveryExt = \common_ext_ExtensionsManager::singleton()->getExtensionById('taoDelivery');
        $deliveryServerConfig = $deliveryExt->getConfig('deliveryServer');
        $deliveryServerConfig->setOption('deliveryContainer', 'oat\\taoDelivery\\helper\\container\\DeliveryClientContainer');
        $deliveryExt->setConfig('deliveryServer', $deliveryServerConfig);

        $itemQtiExt = \common_ext_ExtensionsManager::singleton()->getExtensionById('taoQtiItem');
        $compilerClassConfig = 'oat\\taoQtiItem\\model\\QtiJsonItemCompiler';
        $itemQtiExt->setConfig('compilerClass', $compilerClassConfig);

        $testQtiExt = \common_ext_ExtensionsManager::singleton()->getExtensionById('taoQtiTest');
        $testRunnerConfig = $testQtiExt->getConfig('testRunner');
        $testRunnerConfig['test-session'] = 'oat\\taoQtiTest\\models\\runner\\session\\TestSession';
        $testQtiExt->setConfig('testRunner', $testRunnerConfig);

        return new \common_report_Report(\common_report_Report::TYPE_SUCCESS, 'New test runner activated');
    }
}
```

**UPDATE**

Thanks to JS we now have ready-made scripts to switch between test runners.

```
php index.php '\oat\taoQtiTest\scripts\install\SetNewTestRunner'
php index.php '\oat\taoQtiTest\scripts\install\SetOldTestRunner'
```