The `Entity` class is the parent class of the entity system as well as all of it's EntityComponents.
To use this class, include
```cs
using WarWolfWorks.EntitiesSystem;
```
at the top of your script.

## Setup
To use the `Entity` class, you must first inherit from it, as it is an [abstract class](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract); Let's start by making a `Player` script:
```cs
using System;
using WarWolfWorks.EntitiesSystem;

namespace AwesomeJoJoGame.EntitiesSystem
{
    public sealed class Player : Entity
    {
        public override Type EntityType => typeof(Player);
    }
}
```

The key takeaway here is to override the `EntityType` field with a type, as this is the only abstract field of the `Entity` class. In this case, the player (usually) doesn't have a sub-type, so let's just pass it's own type.

Now let's say that you want to expose the `Rigidbody` to your components; 
The standard approach would be to draw it inside MonoBehaviour's `Awake()` method with `GetComponent<Rigidbody>`, however, most unity methods have an overridable alternative in the `Entity` class (EntityComponent behaves in the same way), which are required to be used instead of the standard MonoBehaviour method.

Here's an example:

**"Standard" Approach**
```cs
using UnityEngine;

namespace AwesomeJoJoGame
{
    public sealed class Player : MonoBehaviour
    {
        public Rigidbody Rigidbody { get; private set; }

        private void Awake()
        {
            Rigidbody = GetComponent<Rigidbody>();
        }
    }
}
```

**Entity Approach**
```cs
using System;
using UnityEngine;
using WarWolfWorks.EntitiesSystem;

namespace AwesomeJoJoGame.EntitiesSystem
{
    public sealed class Player : Entity
    {
        public override Type EntityType => typeof(Player);
        public Rigidbody Rigidbody { get; private set; }

        protected override void OnAwake()
        {
            Rigidbody = GetComponent<Rigidbody>();
        }
    }
}
```

## More Examples
Now of course, the player wouldn't be the only entity in the game, otherwise it would defeat the whole point of having an Entity system. So let's make an two enemies `Slime` and `Zombie` with the sub-type `Enemy`:

### `Enemy.cs`
```cs
using System;
using WarWolfWorks.EntitiesSystem;

namespace AwesomeJoJoGame.EntitesSystem
{
	public abstract class Enemy : Entity
	{
        public override Type EntityType => typeof(Enemy);

        public Entity Target { get; protected set; }

        public abstract bool Harmful { get; }

        [HideInInspector]
        public bool AIActive;

        protected abstract void AI();

        protected override void OnAwake()
        {
            Target = EntityManager.Find(e => e.IsEntity(typeof(Player)));
        }

        protected override void OnFixed()
        {
            if(AIActive) AI();
        }
    }
}
```
### `Slime.cs`
```cs
namespace AwesomeJoJoGame.EntitiesSystem
{
	public class Slime : Enemy
	{
        public override bool Harmful => false;

        protected override void AI()
        {
            //Some sort of Jumping mechanic, idk
        }
    }
}
```
### `Zombie.cs`
```cs
using UnityEngine;

namespace AwesomeJoJoGame.EntitiesSystem
{
	public class Zombie : Enemy
	{
        public override bool Harmful => true;

        [SerializeField]
        private float Speed;

        protected override void AI()
        {
            transform.position = Vector3.MoveTowards(transform.position, Target.Position, Speed);
        }
    }
}
```

You can also make multiple sub-types, like a `Boss` class which would be an [abstract class](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract) that inherits from `Enemy`:
```cs
using System;

namespace AwesomeJoJoGame.EntitiesSystem
{
	public abstract class Boss : Enemy
	{
        public override sealed bool Harmful => true;

        public override sealed Type EntityType => typeof(Boss);
    }
}
```

## Supported Systems
The Entity system also has some pre-made systems that are supported by default:
### Parenting system
To use it, implement the `IEntityParentable` class after the inherited entity type; Then, implement both the `Entity Parent` field as well as `event Action<Entity, Entity> OnParentSet`; If you're unsure of how you want to implement it, a simple way would be:
```cs
using System;
using WarWolfWorks.EntitiesSystem;
using WarWolfWorks.Interfaces;

namespace AwesomeJoJoGame.EntitiesSystem
{
	public abstract class Enemy : Entity, IEntityParentable
	{
        public override bool Harmful => true;

        public override Type EntityType => typeof(Enemy);

        private Entity parent;
        public Entity Parent
        {
            get => parent;
            set
            {
                if (parent == value)
                    return;
                parent = value;
                OnParentSet?.Invoke(this, parent);
            }
        }

        public event Action<Entity, Entity> OnParentSet;
    }
}
```