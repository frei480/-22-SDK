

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


| » Нет разделов более высокого уровня « ksGetCursorPosition - Пример использования | Scroll |
| --- | --- |
  
//получить координаты курсора

typeCursorPos = YesNo("С учетом привязок?") == 1 ? 1 : 0;

int j ;

double x, y;

do {

ksGetCursorPosition(&x, &y, typeCursorPos); // координаты курсора в миллиметрах,

// 0 - без учета привязок 1 - с учетом привязок,

char buf[255];

sprintf(buf, " x = %0.2f y = %0.2f; Продолжать? ", x, y);

j = YesNo(buf);

} while(j == 1);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |