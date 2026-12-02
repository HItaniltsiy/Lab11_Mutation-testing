# Лаборатори 11 — PIT ашиглан тестийн чанарыг хэмжих

Овог нэр — О. Доржсамбуу  
Оюутны код — B232270071

## Ажиллуулсан орчин

`java -version`

```text
openjdk version "21.0.7" 2025-04-15
OpenJDK Runtime Environment (build 21.0.7+-13880790-b1038.58)
OpenJDK 64-Bit Server VM (build 21.0.7+-13880790-b1038.58, mixed mode)
```

`mvn -version`

```text
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\Program Files\Apache\Maven\apache-maven-3.9.16
Java version: 21.0.7, vendor: JetBrains s.r.o., runtime: C:\Program Files\Android\Android Studio\jbr
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

## Эхний хэмжилт

JaCoCo мөрийн хамралтыг **25/25 (100%)**, салааны хамралтыг **38/41 (92%)** гэж хэмжсэн. PIT нийт 63 мутантаас **17-г (27%)** илрүүлсэн бөгөөд 46 нь амьд үлдсэн. Starter тестүүд бүх мөрийг ажиллуулсан ч олон тохиолдолд үр дүнг зөвхөн `null` эсэхээр эсвэл зөвшөөрөгдөх мужид багтсан эсэхээр шалгасан тул буруу үр дүн тестийг унагаагүй.

![Starter тестийн JaCoCo тайлан](results/jacoco-start.png)

[Maven verify](results/mvn-verify-start.txt) · [JaCoCo CSV](results/jacoco-start.csv) · [PIT-ийн бүтэн гаралт](results/pit-start.txt)
