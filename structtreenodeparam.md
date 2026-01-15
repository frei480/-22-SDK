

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


| [Структуры параметров и константы](3d_define.md) > [Структуры параметров библиотек ](bk1803365.md) TreeNodeParam - Структура параметров узла дерева библиотеки документов, библиотеки атрибутов | Scroll [ [ [ ](structtreenodeparamw.md "К следующему разделу")](bk1803365.md "На уровень выше")](structlibrarystyleparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данных параметров при использовании Automation - интерфейс [ksTreeNodeParam](kstreenodeparam.md).

| long | type | \- тип узла: корень, папка, файл (из [LtNodeType ](ltnodetype.md)), |
| --- | --- | --- |
| char | name [MAX_TEXT_LENGTH] | \- имя узла, |
| reference | comment | \- комментарий - динамический массив CHAR_STR_ARR (динамический массив строк символов), |
| reference | nodes | \- динамический массив узлов [TreeNodeParam.](structtreenodeparam.md) |
  
Примечание.

При использовании Unicode следует использовать структуру параметров [TreeNodeParamW](structtreenodeparamw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |