
##Mitä pitää tehdä kun tekee oman componentin
###app.module.ts


    import { ADemo } from './home/ademo';
    ...
    @NgModule({
        ...
        declarations: [..., ADemo, ...],
        ...
    })

###home.components.ts

  Mainitse templatessa

    <ademo></ademo>

##Mitä pitää tehdä kun tekee oman componentin käyttäen moduulia
###app.module.ts

    import { AccordionModule } from 'ng2-bootstrap';
    import { AccordionDemoComponent } from './home/accord-test';
    ...
    @NgModule({
        ...
        declarations: [..., AccordionDemoComponent, ...],
        imports: [..., AccordionModule, ...],
        ...
    })

###home.components.ts

Mainitse templatessa

    <accordion-demo></accordion-demo>

##Mistä opin juttui

    https://justindujardin.github.io/ng2-material/#/
    http://valor-software.com/ng2-bootstrap/
    http://stackoverflow.com/questions/39410417/how-to-import-component-into-another-root-component-in-angular-2
    http://learnangular2.com/
