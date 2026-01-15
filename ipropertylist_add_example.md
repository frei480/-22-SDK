

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « Пример передачи в список массива | Scroll |
| --- | --- |
  
long varsCount = 100;

// Массив для наполнения комбобокса

SAFEARRAYBOUND sabNewArray;

sabNewArray.cElements = varsCount;

sabNewArray.lLbound = 0;

SAFEARRAY * pSafe = ::SafeArrayCreate( VT_R8, 1, &sabNewArray );

if( pSafe )

{

for ( long j = 0; j < varsCount; j++ )

{

double val = j * 0.5;

::SafeArrayPutElement( pSafe, &j, &val);

}

_variant_t varArr;

varArr.vt = VT_ARRAY | VT_R8;

varArr.parray = pSafe;

// Передадим массив значений в контрол

dt->Add( varArr );

\---

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |