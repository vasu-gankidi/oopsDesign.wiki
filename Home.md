## Dependencies

- Dependencies between objects, i.e., what one object knows about another.
- The coupling between objects should be reduced to the maximum extent.

### Example

```ruby
class Gear
  attr_reader :chainring, :cog, :rim, :tire

  def initialize(chainring, cog, rim, tire)
    @chainring = chainring
    @cog = cog
    @rim = rim
    @tire = tire
  end

  def gear_inches
    ratio * Wheel.new(rim, tire).diameter
  end

  def ratio
    chainring / cog.to_f
  end
end

class Wheel
  attr_reader :rim, :tire

  def initialize(rim, tire)
    @rim = rim
    @tire = tire
  end

  def diameter
    rim + (tire * 2)
  end
end

Gear.new(52, 11, 26, 1.5).gear_inches
```

## Reducing the dependencies, between classes.
- by passing the object instead of creating inside class.
- i.e. one object should know much less about implemenation of another object behavior.
- Gear doesn't know how and what are required to calculate diameter of the object, that is passed to Gear.
- it just knows the behavior i.e. calculate diameter. that's it. 
- Below is Dependency Injection (DI) - Gear only needs to know that injected object responds to diameter.

## Example

```ruby
class Gear
  attr_reader :chainring, :cog, :Wheel

  def initialize(chainring, cog, wheel)
    @chainring = chainring
    @cog = cog
	@Wheel=wheel
  end

  def gear_inches
    ratio * Wheel.diameter
  end

  def ratio
    chainring / cog.to_f
  end
end

class Wheel
  attr_reader :rim, :tire

  def initialize(rim, tire)
    @rim = rim
    @tire = tire
  end

  def diameter
    rim + (tire * 2)
  end
end

class Cylinder
  attr_reader :metal, :tire

  def initialize(metal, tire)
    @metal = metal
	@tire = tire
  end
  
  def diameter
    metal + tire + 2
  end

wheel=Wheel.new(26,1.5)
cylinder=Cylinder.new(3,1)

Gear.new(52, 11, wheel).gear_inches
Gear.new(43, 12, cylinder).gear_inches
