1. Diferența dintre iluminarea reală și cea din OpenGL
   Iluminarea in lumea reala se comporta fizic corect, cu reflectii, umbre si refractii. In OpenGL iluminarea este doar o aproximare matematica simplificata.
2. Câte surse de lumină suportă OpenGL în OpenTK?
   OpenGL in OpenTK suporta maximum 8 surse de lumina, de la GL_LIGHT0 la GL_LIGHT7.
3. Ce este iluminarea de material și unde se folosește?
   Iluminarea de material reprezinta modul in care un obiect reflecta lumina (ambient, difuz, specular) si este folosita cand iluminarea OpenGL este activata pentru a controla aspectul suprafetelor.
4. Ce efect are o lumină secundară față de o singură lumină?
   O sursa secundara de lumina face obiectele mai bine iluminate, scoate mai multe detalii in evidenta si reduce zonele intunecate fata de o singura sursa de lumina.
