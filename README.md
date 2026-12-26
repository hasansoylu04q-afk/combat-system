
class CombatSystem {
  constructor() {
    this.entities = new Map();
    this.weapons = new Map();
  }

  createEntity(id, stats = {}) {
    const entity = {
      id,
      maxHealth: stats.maxHealth ?? 100,
      health: stats.health ?? stats.maxHealth ?? 100,
      attack: stats.attack ?? 10,
      defense: stats.defense ?? 0,
      alive: true,
      cooldowns: {},
      effects: []
    };

    this.entities.set(id, entity);
    return entity;
  }

  createWeapon(id, config = {}) {
    this.weapons.set(id, {
      damage: config.damage ?? 10,
      type: config.type ?? "melee",
      cooldown: config.cooldown ?? 500,
      criticalChance: config.criticalChance ?? 0.1,
      range: config.range ?? Infinity
    });
  }

  attack(attackerId, targetId, weaponId) {
    const attacker = this.entities.get(attackerId);
    const target = this.entities.get(targetId);
    const weapon = this.weapons.get(weaponId);

    if (!attacker || !target || !weapon)
      return { success: false, reason: "Invalid entity or weapon" };

    if (!attacker.alive || !target.alive)
      return { success: false, reason: "Entity defeated" };

    const now = Date.now();

    if (now < (attacker.cooldowns[weaponId] || 0))
      return { success: false, reason: "Weapon cooling down" };

    attacker.cooldowns[weaponId] = now + weapon.cooldown;

    const critical = Math.random() < weapon.criticalChance;
    const rawDamage = attacker.attack + weapon.damage;
    const damage = Math.max(
      1,
      Math.round(rawDamage * (critical ? 2 : 1) - target.defense)
    );

    target.health = Math.max(0, target.health - damage);

    if (target.health === 0)
      target.alive = false;

    return {
      success: true,
      damage,
      critical,
      defeated: !target.alive,
      remainingHealth: target.health
    };
  }

  heal(entityId, amount) {
    const entity = this.entities.get(entityId);
    if (!entity || !entity.alive) return false;

    entity.health = Math.min(
      entity.maxHealth,
      entity.health + amount
    );

    return entity.health;
  }

  addEffect(entityId, effect) {
    const entity = this.entities.get(entityId);
    if (!entity || !entity.alive) return false;

    entity.effects.push({
      ...effect,
      expiresAt: Date.now() + effect.duration
    });

    return true;
  }

  getStats(entityId) {
    const entity = this.entities.get(entityId);
    if (!entity) return null;

    return {
      id: entity.id,
      health: entity.health,
      maxHealth: entity.maxHealth,
      defense: entity.defense,
      alive: entity.alive
    };
  }

  removeEntity(entityId) {
    return this.entities.delete(entityId);
  }
}

// Example setup
const combat = new CombatSystem();

combat.createEntity("player", {
  maxHealth: 150,
  attack: 20,
  defense: 5
});

combat.createEntity("enemy", {
  maxHealth: 100,
  attack: 10,
  defense: 3
});

combat.createWeapon("iron_sword", {
  damage: 25,
  type: "melee",
  cooldown: 500,
  criticalChance: 0.2
});

// Attack
const result = combat.attack(
  "player",
  "enemy",
  "iron_sword"
);

console.log(result);
console.log(combat.getStats("enemy"));

