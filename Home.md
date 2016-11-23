Welcome to the cucumber-parallel-test-gradle-plugin wiki!

На вход плагину подать папку из которой брать фичи
Один раннер на одну фичу
**Пример раннера**

@RunWith(Cucumber.class)
@CucumberOptions(
        glue = {"ru/alfabank/tests/steps"},
        format = {"pretty","json:build/cucumber/cucumber<INDX>.json"},
        features = {"build/resources/test/<features>/<Название_фичи>.feature"}
)
public class GradleTestRunner<INDX> {

}
