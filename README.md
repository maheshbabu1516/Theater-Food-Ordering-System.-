Theater Food Ordering System.
Code.

class OrderManager:
    def __init__(self):
        self.orders = {}
        self.menu = {
            1: {"item": "Hot Dog", "price": 3.50},
            2: {"item": "Popcorn", "price": 2.00},
            3: {"item": "Soda", "price": 1.50},
            4: {"item": "Nachos", "price": 4.00},
            5: {"item": "Pretzel", "price": 2.50}
        }

    def create_order(self, order_id, item_numbers):
        items = []
        total_price = 0

        for num in item_numbers:
            if num not in self.menu:
                print(f"Invalid item number '{num}'. Please choose from the menu.")
                return
            items.append(self.menu[num]["item"])
            total_price += self.menu[num]["price"]

        if order_id in self.orders:
            print("Order ID already exists. Please choose a different one.")
        else:
            self.orders[order_id] = {"items": items, "total_price": total_price}
            print(f"Order {order_id} created successfully.")

    def read_order(self, order_id):
        if order_id in self.orders:
            order = self.orders[order_id]
            print(f"Order ID: {order_id}, Items: {order['items']}, Total Price: ${order['total_price']:.2f}")
        else:
            print("Order not found.")

    def update_order(self, order_id, new_item_numbers):
        items = []
        total_price = 0

        for num in new_item_numbers:
            if num not in self.menu:
                print(f"Invalid item number '{num}'. Please choose from the menu.")
                return
            items.append(self.menu[num]["item"])
            total_price += self.menu[num]["price"]

        if order_id in self.orders:
            self.orders[order_id] = {"items": items, "total_price": total_price}
            print(f"Order {order_id} updated successfully.")
        else:
            print("Order not found.")

    def delete_order(self, order_id):
        if order_id in self.orders:
            del self.orders[order_id]
            print(f"Order {order_id} deleted successfully.")
        else:
            print("Order not found.")

class ConcessionStand:
    def automate_concession_orders(self, order_id):
        # Simulate automation of ordering and delivery
        print(f"Order {order_id} is being processed and delivered.")

    def track_order_fulfillment(self, fulfillment_data):
        # Simulate tracking order fulfillment
        print("Tracking order fulfillment...")
        print(f"Fulfillment data: {fulfillment_data}")

# Main function to interact with the user
def main():
    order_manager = OrderManager()

    while True:
        print("\nConcession Stand Automation System")
        print("1. Create Order")
        print("2. Read Order")
        print("3. Update Order")
        print("4. Delete Order")
        print("5. Automate Concession Order")
        print("6. Track Order Fulfillment")
        print("7. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            order_id = input("Enter Order ID: ")
            item_numbers = input("Enter item numbers (separated by commas): ").split(",")
            order_manager.create_order(order_id, [int(num) for num in item_numbers])
        elif choice == "2":
            order_id = input("Enter Order ID: ")
            order_manager.read_order(order_id)
        elif choice == "3":
            order_id = input("Enter Order ID: ")
            new_item_numbers = input("Enter new item numbers (separated by commas): ").split(",")
            order_manager.update_order(order_id, [int(num) for num in new_item_numbers])
        elif choice == "4":
            order_id = input("Enter Order ID: ")
            order_manager.delete_order(order_id)
        elif choice == "5":
            order_id = input("Enter Order ID to automate: ")
            ConcessionStand().automate_concession_orders(order_id)
        elif choice == "6":
            fulfillment_data = input("Enter fulfillment data: ")
            ConcessionStand().track_order_fulfillment(fulfillment_data)
        elif choice == "7":
            print("Exiting...")
            break
        else:
            print("Invalid choice. Please try again.")

    # Display final bills for all orders before exiting
    print("\nFinal Bills:")
    for order_id, order_info in order_manager.orders.items():
        print(f"Order ID: {order_id}, Items: {order_info['items']}, Total Price: ${order_info['total_price']:.2f}")

if __name__ == "__main__":
    main()
