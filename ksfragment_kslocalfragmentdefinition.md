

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Фрагмент (Интерфейс ksFragment) ](ksfragment.md) > [ksFragment - методы ](ksfragment_methods.md) ksLocalFragmentDefinition - Определить данные для последующей вставки локального фрагмента по ссылке | Scroll [ [ [ ](ksfragment_ksreadfragment.md "К следующему разделу")](ksfragment_methods.md "На уровень выше")](ksfragment_ksinsertfragmentex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragment.md)

Аналог данного метода при использовании API экспортных функций - [LocalFragmentDefinition](localfragmentdefinition.md).

Синтаксис Automation:

long ksLocalFragmentDefinition (LPCTSTR comment);

Входной параметр:

| comment | \- имя вставки. |
| --- | --- |
  
Возвращаемое значение:

| указатель на определение фрагмента | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Вставка ссылки на фрагмент производится с помощью функции [ksInsertFragment](ksfragment_ksinsertfragment.md). Указатель на определение фрагмента возвращается при окончании описания - функцией [ksCloseLocalFragmentDefinition](ksfragment_kscloselocalfragmentdefinition.md).

Отдельного файла фрагмента нет; "тело" фрагмента хранится в документе.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |