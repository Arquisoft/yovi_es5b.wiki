Para ello habra que modificar el archivo `cli.rs`:
1. En la cabecera del archivo, **añadimos el Nombre de la clase del bot sin .rs** a la declaración `use crate::{...};` (funciona como un import).
2. Para **inscribirlo en el registro de bots**, en la función run_cli_game, modificamos la instanciación de **YBotRegistry** encadenando una nueva llamada: `.with_bot(Arc::new(<Nombre de la clase del bot sin .rs>))`.

Para probarlo por terminal ejecutamos `cargo run -- --mode computer --bot <nombre del bot>`. 
