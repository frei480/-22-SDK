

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


| » Нет разделов более высокого уровня « CreateSheetView, OpenView пример использования | Scroll |
| --- | --- |
  
void OpenView_Example (void)

{

reference view;

int n;

ViewParam *par

par->x=100; par->y=200; par->scale=1; par->ang=0; par.state=0;

CreateSheetView(par,1); /* создать вид 1 */

LineSeg (0, 0, 0, 100, 1); /* объекты записываются */

LineSeg (0, 100, 100, 100, 1); /* в вид 1 */

LineSeg (100, 100, 100, 0, 1);

LineSeg (100, 0, 0, 0, 1);

par->x=300; par->y=200; par->scale=1; par->ang=0; par.state=0;

CreateSheetView(par,2); /* создать вид 2 */

Circle (50, 50, 20, 2); /* объект записывается в вид 2 */

OpenView(1); /* открыть вид 1 */

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |