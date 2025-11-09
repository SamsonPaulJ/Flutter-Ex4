import 'package:flutter/material.dart';

void main() {
  runApp(const CalorieTrackerApp());
}

class CalorieTrackerApp extends StatelessWidget {
  const CalorieTrackerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Calorie Tracker',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.green),
      ),
      home: const CalorieHomePage(),
    );
  }
}

// 1️⃣ Widget Class
class CalorieHomePage extends StatefulWidget {
  const CalorieHomePage({super.key});

  @override
  State<CalorieHomePage> createState() => _CalorieHomePageState();
}

// 2️⃣ State Class
class _CalorieHomePageState extends State<CalorieHomePage> {
  final _formKey = GlobalKey<FormState>();

  // Dropdown selections
  String _selectedMeal = "Breakfast";
  String _selectedFood = "";
  int _totalCalories = 0;
  String _message = "";

  // Food data (example values)
  final Map<String, List<Map<String, dynamic>>> _mealData = {
    "Breakfast": [
      {"food": "Idli", "calories": 60},
      {"food": "Dosa", "calories": 120},
      {"food": "Omelette", "calories": 150},
      {"food": "Tea", "calories": 40},
    ],
    "Lunch": [
      {"food": "Rice", "calories": 200},
      {"food": "Sambar", "calories": 80},
      {"food": "Chicken Curry", "calories": 250},
      {"food": "Curd", "calories": 60},
    ],
    "Dinner": [
      {"food": "Chapati", "calories": 90},
      {"food": "Vegetable Curry", "calories": 120},
      {"food": "Fried Rice", "calories": 220},
      {"food": "Soup", "calories": 70},
    ],
  };

  List<Map<String, dynamic>> _currentFoods = [];

  // Generate food list based on meal
  void _loadFoods() {
    setState(() {
      _currentFoods = _mealData[_selectedMeal]!;
      _selectedFood = "";
      _message = "";
    });
  }

  // Add selected food calories
  void _addCalories() {
    if (_selectedFood.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text("Please select a food item")),
      );
      return;
    }

    final foodItem = _currentFoods
        .firstWhere((item) => item["food"] == _selectedFood, orElse: () => {});
    final foodCalories = foodItem["calories"] ?? 0;

    setState(() {
      _totalCalories += foodCalories as int;
      _message = "✅ Added $_selectedFood ($foodCalories cal)";
    });
  }

  // Reset tracker
  void _resetTracker() {
    setState(() {
      _totalCalories = 0;
      _message = "Tracker reset!";
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Calorie Tracker"),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: CalorieTrackerUI(
        formKey: _formKey,
        selectedMeal: _selectedMeal,
        onMealChanged: (value) {
          setState(() {
            _selectedMeal = value ?? "Breakfast";
          });
        },
        onLoadFoods: _loadFoods,
        currentFoods: _currentFoods,
        selectedFood: _selectedFood,
        onFoodSelected: (value) {
          setState(() {
            _selectedFood = value!;
          });
        },
        onAddCalories: _addCalories,
        onReset: _resetTracker,
        totalCalories: _totalCalories,
        message: _message,
      ),
    );
  }
}

// 3️⃣ UI Widget
class CalorieTrackerUI extends StatelessWidget {
  final GlobalKey<FormState> formKey;
  final String selectedMeal;
  final Function(String?) onMealChanged;
  final Function() onLoadFoods;
  final List<Map<String, dynamic>> currentFoods;
  final String selectedFood;
  final Function(String?) onFoodSelected;
  final Function() onAddCalories;
  final Function() onReset;
  final int totalCalories;
  final String message;

  const CalorieTrackerUI({
    super.key,
    required this.formKey,
    required this.selectedMeal,
    required this.onMealChanged,
    required this.onLoadFoods,
    required this.currentFoods,
    required this.selectedFood,
    required this.onFoodSelected,
    required this.onAddCalories,
    required this.onReset,
    required this.totalCalories,
    required this.message,
  });

  @override
  Widget build(BuildContext context) {
    return Form(
      key: formKey,
      child: Padding(
        padding: const EdgeInsets.all(20),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // Dropdown for meal type
            DropdownButtonFormField<String>(
              initialValue: selectedMeal,
              items: ["Breakfast", "Lunch", "Dinner"]
                  .map((meal) =>
                      DropdownMenuItem<String>(value: meal, child: Text(meal)))
                  .toList(),
              onChanged: onMealChanged,
              decoration: const InputDecoration(
                labelText: "Select Meal",
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 20),

            // Load foods button
            Center(
              child: ElevatedButton(
                onPressed: onLoadFoods,
                child: const Text("Load Foods"),
              ),
            ),
            const SizedBox(height: 20),

            // Food dropdown
            if (currentFoods.isNotEmpty)
              DropdownButtonFormField<String>(
                initialValue: selectedFood.isEmpty ? null : selectedFood,
                items: currentFoods
                    .map((food) => DropdownMenuItem<String>(
                        value: food["food"], child: Text(food["food"])))
                    .toList(),
                onChanged: onFoodSelected,
                decoration: const InputDecoration(
                  labelText: "Select Food Item",
                  border: OutlineInputBorder(),
                ),
              ),
            const SizedBox(height: 20),

            // Add Calories button
            Center(
              child: ElevatedButton(
                onPressed: onAddCalories,
                child: const Text("Add to Tracker"),
              ),
            ),
            const SizedBox(height: 20),

            // Reset button
            Center(
              child: ElevatedButton(
                style: ElevatedButton.styleFrom(backgroundColor: Colors.red),
                onPressed: onReset,
                child: const Text("Reset Tracker"),
              ),
            ),
            const SizedBox(height: 30),

            // Message
            if (message.isNotEmpty)
              Text(
                message,
                style: TextStyle(
                  fontSize: 16,
                  color: message.contains("Added") ? Colors.green : Colors.red,
                  fontWeight: FontWeight.bold,
                ),
              ),
            const SizedBox(height: 20),

            // Total Calories
            Text(
              "🔥 Total Calories: $totalCalories kcal",
              style: const TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
                color: Colors.deepPurple,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
