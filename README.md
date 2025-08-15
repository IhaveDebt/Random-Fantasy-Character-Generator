import java.util.Random;

public class FantasyCharacterGenerator {
    public static void main(String[] args) {
        String[] races = {"Elf", "Human", "Orc", "Dwarf", "Dragonborn", "Goblin"};
        String[] classes = {"Warrior", "Mage", "Rogue", "Paladin", "Ranger", "Necromancer"};
        String[] weapons = {"Sword", "Bow", "Staff", "Dagger", "Axe", "Magic Orb"};
        String[] abilities = {"Fireball", "Healing Light", "Shadow Step", "Thunder Strike", "Invisibility", "Frost Bite"};

        Random rand = new Random();

        String race = races[rand.nextInt(races.length)];
        String charClass = classes[rand.nextInt(classes.length)];
        String weapon = weapons[rand.nextInt(weapons.length)];
        String ability = abilities[rand.nextInt(abilities.length)];

        System.out.println("=== Your Random Fantasy Character ===");
        System.out.println("Race: " + race);
        System.out.println("Class: " + charClass);
        System.out.println("Weapon: " + weapon);
        System.out.println("Special Ability: " + ability);
        System.out.println("====================================");
    }
}
