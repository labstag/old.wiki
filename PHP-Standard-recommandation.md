Page qui affichage les standards de recommandations pour écrire du PHP.

Le premier block de code contient l'exemple mal écrit et l'autre block contient l'exemple corrigé

## Déclaration :
Une variable doit être minimum de 3 caractères
```php
       $Variable_test = 1;
       $variable      = "aa";
       $test          = "Oui, c'est moi";
       $id            = $workflow->id;
       function Machin_bidule_truc(){}

       const idSiteManagerProfile = '1';
```

```php
       $variableTest = 1;
       $variable      = 'aa';
       $test          = "Oui, c'est moi";
       $idWorkflow    = $workflow->id;
       function machinBiduleTruc(){}

       const IDSITEMANAGERPROFILE = '1';
```

## Commentaire :
Pour info, du code commenté, peut être supprimé, les commentaires permettent de savoir qu'est ce que l'on fait.
```php
       //a
```

```php
       // a
```

## Variable ou fonction non appelé:

```php
       $machin = 1;
       $test   = 2;
       echo $machin;
       function test1($a, $b)
       {
           return $a;
       }

       function test2($a)
       {
           return $a.$a;
       }

       echo test(1);
```

```php
       $machin = 1;
       echo $machin;
       function test1($a)
       {
           return $a;
       }

       echo test(1);
```

## Déclaration fonction :

```php
    public static function getWorkflowStatesWithNbDocs($workflowId, $allStates = true)
    {
        // Reste du code
    }
```

```php
    public static function getWorkflowStatesWithNbDocs(
        $workflowId,
        $allStates = true
    )
    {
        // Reste du code
    }
```

## yoda style :
empêche de définir une variable
```php
    $meta = ($idDoc == false);
```

```php
    $meta = (false == $idDoc);
```

## Alignement égal :

```php
    $meta['sigle_uo']     =     $folder->id_div4;
    $meta['code_uo'] = $codeUO;
```

```php
    $meta['sigle_uo'] = $folder->id_div4;
    $meta['code_uo']  = $codeUO;
```

## Assignation array :

```php
    $machin = array();
    $test   = array(
        'a' => 1,
        'b' => 2
    );
```

```php
    $machin = [];
    $test   = [
        'a' => 1,
        'b' => 2,
    ];
```

## Lines :

```php
    biduleFonction1($param1,$param2, $param3, $param4, $param5, $param6, $param7, $param8);
    biduleFonction2($param1,$param2);
```

```php
    biduleFonction1(
        $param1,
        $param2,
        $param3,
        $param4,
        $param5,
        $param6,
        $param7,
        $param8
    );
    biduleFonction2($param1, $param2);
```

## for / foreach / while:

```php
    for($i=1;$i<(cfg('nb_id_div')+1);++$i)
    {
        $ignore[$i] = 'i_id_div'.$i;
    }

    foreach($index as $index => $row)
    {
        if($index==0){
            $test = 1;
        }else{
            $test = 2;
        }
    }

    foreach($tab as $index => $row)
    {
        $tab[] = $row;
    }

    foreach($tab as $index => $row)
    {
        $tab[] = $index;
    }

    foreach($tab as $index => $row)
    {
        $tab[$index] = $row."a";
    }
    
```

```php
    $nbIdDiv = (cfg('nb_id_div') + 1);
    for ($i = 1; $i < nbIdDiv; ++$i) {
        $ignore[$i] = 'i_id_div'.$i;
    }

    foreach ($tab as $index => $row) {
        if ($index == 0) {
            $test = 1;
            continue;
        }
        $test = 2;
    }

    foreach ($tab as $row) {
        $tab[] = $row;
    }

    foreach (array_keys($tab ) as $index) {
        $tab[] = $index;
    }

    foreach($tab as &$row)
    {
        $row = $row."a";
    }
```

## ternaire :

```php
    $meta = isset($ma)?$ma:null;
```

```php
    $meta = isset($ma) ? $ma : null;
```

## if:

```php
    if($machin=='a')
    {
        echo "oui";
    }elseif($bidule=='b'){
        echo "non";
    }
```

```php
    if ($machin == 'a') {
        echo "oui";
    } elseif ($bidule == 'b') {
        echo "non";
    }
```

## fonction:

```php
    function machin($a){
        return $a;
    }
```

```php
    function machin($a)
    {
        return $a;
    }
```

## switch:

```php
    switch ($result) {
    case 1:
    Model_DocumentsDB::addToMetadata($document->id, 'adcf_date_relance_collab_7', date('Y-m-d H:i:s'));
    break;
    case 2:
    Model_DocumentsDB::addToMetadata($document->id, 'adcf_date_relance_collab_14', date('Y-m-d H:i:s'));
    break;
    default:
    return false;
    }
```

```php
    switch ($result) {
        case 1:
            Model_DocumentsDB::addToMetadata(
                $document->id,
                'adcf_date_relance_collab_7',
                date('Y-m-d H:i:s')
            );

            break;
        case 2:
            Model_DocumentsDB::addToMetadata(
                $document->id,
                'adcf_date_relance_collab_14',
                date('Y-m-d H:i:s')
            );

            break;
        default:
            return false;
    }
```

## Return :

```php
    $query = $dql->execute()->fetchAll();

    return $query;
```

```php
    return $dql->execute()->fetchAll();
```

## ELSE :

```php
    function test($a, $b)
    {
        if ($a == $b) {
            return false;
        } else {
            return true;
        }
    }
```

```php
    function test($a, $b)
    {
        if ($a == $b) {
            return false;
        }

        return true;
    }
```

## Requête base de données :

```php
    $result1 = qb_update('eparapheur2_archive_action')->input($actionInfo)->where('id', $actionInfo['id'])->execute();

    $result2 = qb_update('eparapheur2_archive_action')
    ->input($actionInfo)
    ->where('id', $actionInfo['id'])
    ->execute();
```

```php
    $dql = qb_update('eparapheur2_archive_action');
    $qbl->input($actionInfo);
    $qbl->where('id', $actionInfo['id']);
    $result1 = $dql->execute();

    $dql = qb_update('eparapheur2_archive_action');
    $qbl->input($actionInfo);
    $qbl->where('id', $actionInfo['id']);
    $result2 = $dql->execute();
```

# Astuces

## Commentaire :
permet ainsi de savoir que la variable $tokenStorage provient de la classe TokenStorage
```php
    /** @var TokenStorage $tokenStorage */
    $tokenStorage = $this->get('security.token_storage');
```