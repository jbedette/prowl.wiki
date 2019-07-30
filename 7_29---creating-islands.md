1. where is entity generation happening
2. how is entity generation happening 
3. how/where are systems being called
4. how is it being displayed 

7/29
marker -> essentially enum for identifying entitity

to initialize island we want to put something into "setup" 
  setup is a dispatcher that happens once

  1. open dispacther_builder
  2. make island_setup.rs

  3. take a peek at boilerplate systems
  4. always make a SystamData type, 
      and set it equal to a unit,
      it will become a tuple
      
      add the fn run

  5. make the island_component.rs
    - pub mod island_component
  6. pass up files through mod directory organization
  7. add the mod thing to main
  8. register component in actors mod.rs
    - pub fn register(world: &mut World){
      world.register::<islands::island_component::Island()>();
    }
  9. register component in main
  10. create islands in loop, syntax 
      for _ in 0..100{
        .with(components::foo)
        .with(components::bar)
        .build();
      }
  11. in system
    a. for the run func
        destructure data
        let (isl, pos) = data;
  
  12. in dispatcher_builder 
      - this is where you add systems to game
      - sort of like a contructor

  notes:
    interactions must happen after execute
  

Targeting entities
  add entities to sysdata, add to destructuring

panel has widgets to dispaly, uibody and uiborder are just layout and color, 
1. create panel
2. 
2. panels. insert, takes entity and the component you created



to add on turn, add it to the turn dispatcher
