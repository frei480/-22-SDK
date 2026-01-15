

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


| » Нет разделов более высокого уровня « MtrForIGES - Пример использования | Scroll |
| --- | --- |
  
double commonArray[2][2]; // матрица 2*2 поворота,

//умноженная предварительно на масштаб

double moveArray[2]; // матрица сдвига умноженная предварительно на масштаб

// заполним матрицы

commonArray[0][0] = 2.0;

commonArray[0][1] = 0.0;

commonArray[1][0] = 0.0;

commonArray[1][1] = -2.0;

moveArray[0] = 20.0; // сдвиг по X

moveArray[1] = 0.0; // сдвиг по Y

LineSeg(0, 0, 10, 10, 1);

//создание матрицы трансформации - симметрия по Х и с масштабом 2 и сдвиг на 10мм

if (::MtrForIGES(commonArray, moveArray)) {

LineSeg(0, 0, 10, 10, 1);

DeleteMtr();

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |