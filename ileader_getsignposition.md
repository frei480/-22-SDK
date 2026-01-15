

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс ILeader ](ileader.md) > [ILeader методы](ileader_methods.md) GetSignPosition - Получить координаты точки привязки знака на линии выноски | Scroll [ [ [ ](ileader_setsignposition.md "К следующему разделу")](ileader_methods.md "На уровень выше")](ileader_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ileader.md)

Синтаксис Automation:

BOOL GetSignPosition( long BranchIndex, double * X, double * Y );

Синтаксис COM:

HRESULT GetSignPosition( long BranchIndex, double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| BranchIndex | \- индекс ответвления. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точки привязки. |
| --- | --- |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |