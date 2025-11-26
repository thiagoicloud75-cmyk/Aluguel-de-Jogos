from abc import ABC, abstractmethod
from dataclasses import dataclass, asdict
from datetime import datetime, date
from typing import Optional




@dataclass
class Entity:
id: int




@dataclass
class Game(Entity):
title: str
platform: str
daily_rate: float
available: bool = True




@dataclass
class Customer(Entity):
name: str
email: str




class RentalStatus:
ONGOING = 'ongoing'
RETURNED = 'returned'




@dataclass
class Rental(Entity):
game_id: int
customer_id: int
rent_date: str # ISO date
expected_return_date: str # ISO date
return_date: Optional[str] = None
status: str = RentalStatus.ONGOING


def mark_returned(self, return_date: Optional[str] = None):
self.return_date = return_date or date.today().isoformat()
self.status = RentalStatus.RETURNED




# Abstração via interface para repositório
class RepositoryInterface(ABC):
@abstractmethod
def save(self):
pass


@abstractmethod
def load(self):
pass
