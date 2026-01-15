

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Фрагмент (Интерфейс ksFragment) ](ksfragment.md) > [ksFragment - методы ](ksfragment_methods.md) ksCloseLocalFragmentDefinition - Закончить определение локального фрагмента | Scroll [ [ [ ](ksfragment_ksfragmentdefinition.md "К следующему разделу")](ksfragment_methods.md "На уровень выше")](ksfragment_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragment.md)

Синтаксис Automation:

long ksCloseLocalFragmentDefinition();

Возвращаемое значение:

| указатель на определение фрагмента | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Все объекты вида, вводимые между операторами [ksLocalFragmentDefinition](ksfragment_kslocalfragmentdefinition.md) и ksCloseLocalFragmentDefinition, принадлежат локальному фрагменту.

Возвращаемый указатель используется в функциях [ksInsertFragment](ksfragment_ksinsertfragment.md), [ksDeleteObj](ksdocument2d_ksdeleteobj.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |