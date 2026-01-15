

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Сборка ](bc3308967.md) > [Интерфейс ILoadCombination ](iloadcombination.md) > [ILoadCombination - методы ](iloadcombination_methods.md) Delete - Удалить набор | Scroll [ [ [ ](iloadcombination_deleteex.md "К следующему разделу")](iloadcombination_methods.md "На уровень выше")](iloadcombination_create.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloadcombination.md)

Синтаксис Automation:

BOOL Delete( VARIANT loadCombinationIndex )

Синтаксис COM:

HRESULT Delete([in] VARIANT loadCombinationIndex, [out, retval] BOOL * result );

Входные параметры:

| loadCombinationIndex | \- тип VARIANT - индекс набора или имя набора. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- удален, |
| --- | --- |
| FALSE | \- не удален. |
  
Примечание:

Метод позволяет удалить пользовательский набор с заданным именем или индексом.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |